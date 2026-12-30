# Plan C: EC2-Instanz als Terraform-Runner (SSM + tmux)

**Ziel:** Terraform läuft auf einer kleinen EC2-Instanz im AWS-Account, nicht in CloudShell und nicht auf dem PC.

- **Keine Timeouts:** `terraform apply` läuft in `tmux` weiter, auch wenn die Verbindung abreißt oder CloudShell bzw. der Browser beendet wird.
- **Keine ablaufenden Credentials:** Die Instanz bekommt eine IAM-Rolle (Instance Profile). AWS erneuert deren Credentials automatisch.
- **Kein offener Port:** Die Verbindung läuft über **SSM Session Manager**, ohne SSH und ohne Inbound-Regel.

```
Browser/Idira ─► AWS-Konsole ─► CloudShell ──(aws ssm start-session)──► tf-runner (EC2, Region frei wählbar)
                                                                          └─ tmux ─ terraform apply
                                                                          └─ IAM-Rolle tf-runner (Admin)
```

**Kosten:** t3.large in eu-west-1 kostet ca. 0,09 USD pro Stunde, also etwa 2,20 USD pro Tag. Gestoppt kostet nur das 30-GB-Volume, ca. 2,60 USD im Monat.
**Dauer der Einrichtung:** ca. 15 Minuten.

> **Sicherheit:** Die Instanz hat **Admin-Rechte**, denn Terraform muss VPCs, IAM-Rollen, Cloud WAN usw. anlegen.
> Deshalb: keine Inbound-Regeln, IMDSv2 erzwungen, verschlüsseltes Volume, und die Instanz stoppen, wenn du sie nicht brauchst.
> Prüfe, ob ein solcher Runner nach euren Firmenrichtlinien erlaubt ist.

---

## Teil 1: Runner anlegen (in CloudShell, einmalig)

Alle Befehle in CloudShell in Region **eu-west-1** ausführen. Jeder Block dauert nur Sekunden, die CloudShell-Timeouts stören hier also nicht.

### 1.1 Variablen setzen

> **Wichtig:** CloudShell setzt `AWS_REGION` auf die Region der Konsole, und diese Variable hat **Vorrang** vor `AWS_DEFAULT_REGION`.
> Ohne `export AWS_REGION=…` landet der Runner in der Region, die gerade in der Konsole gewählt ist. Beim ersten Durchlauf war das eu-central-1.
> Für das Lab ist das egal, aber alle Runner-Befehle (`ssm start-session`, `ec2 stop/start-instances`) brauchen dann `--region <runner-region>`.

```bash
export AWS_REGION=eu-west-1 AWS_DEFAULT_REGION=eu-west-1
ACC=$(aws sts get-caller-identity --query Account --output text)
BUCKET=tf-runner-$ACC
echo "Account: $ACC  Bucket: $BUCKET"
```

### 1.2 IAM-Rolle und Instance Profile
```bash
aws iam create-role --role-name tf-runner \
  --assume-role-policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"ec2.amazonaws.com"},"Action":"sts:AssumeRole"}]}' \
  --query 'Role.Arn' --output text
aws iam attach-role-policy --role-name tf-runner --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
aws iam attach-role-policy --role-name tf-runner --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam create-instance-profile --instance-profile-name tf-runner --query 'InstanceProfile.Arn' --output text
aws iam add-role-to-instance-profile --instance-profile-name tf-runner --role-name tf-runner
sleep 15   # IAM braucht ein paar Sekunden, bis das Profil nutzbar ist
```
Wenn euer Account für neue Rollen eine Permissions Boundary verlangt, bei `create-role` zusätzlich `--permissions-boundary <arn>` angeben.

### 1.3 Netzwerk: Default-VPC anlegen
In eu-west-1 gibt es keine Default-VPC. Diese Variante ist die einfachste: öffentliche Subnetze, Internet Gateway und keine NAT-Kosten. Der Runner braucht ausgehendes Internet für SSM, GitHub, die Terraform Registry und SCM.
```bash
aws ec2 create-default-vpc --query 'Vpc.VpcId' --output text 2>/dev/null || echo "Default-VPC existiert schon"
VPC=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true --query 'Vpcs[0].VpcId' --output text)
SUBNET=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC Name=default-for-az,Values=true --query 'Subnets[0].SubnetId' --output text)
SG=$(aws ec2 create-security-group --vpc-id $VPC --group-name tf-runner --description "tf-runner - no inbound" --query 'GroupId' --output text)
echo "VPC: $VPC  Subnet: $SUBNET  SG: $SG"
```
- Die Default-VPC belegt einen Platz im VPC-Limit (20 in eu-west-1, das reicht).
- Die Security Group hat **keine Inbound-Regel**, ausgehend ist alles erlaubt (Standard).
- Die öffentliche IP wird automatisch vergeben. Das ist **keine** Elastic IP und zählt nicht gegen das EIP-Limit.

### 1.4 Init-Skript für die Instanz
```bash
cat > /tmp/runner-init.sh <<'EOF'
#!/bin/bash
set -e
dnf install -y git tmux unzip openssl
curl -sLo /tmp/tf.zip https://releases.hashicorp.com/terraform/1.17.3/terraform_1.17.3_linux_amd64.zip
unzip -o /tmp/tf.zip -d /usr/local/bin && rm /tmp/tf.zip
cat > /etc/profile.d/tf-runner.sh <<'EOP'
export AWS_DEFAULT_REGION=eu-west-1
export TF_PLUGIN_CACHE_DIR=$HOME/.terraform.d/plugin-cache
mkdir -p $TF_PLUGIN_CACHE_DIR
EOP
EOF
```

### 1.5 Instanz starten
```bash
AMI=$(aws ssm get-parameter --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 --query Parameter.Value --output text)
IID=$(aws ec2 run-instances \
  --image-id $AMI --instance-type t3.large \
  --subnet-id $SUBNET --security-group-ids $SG --associate-public-ip-address \
  --iam-instance-profile Name=tf-runner \
  --metadata-options HttpTokens=required,HttpEndpoint=enabled \
  --block-device-mappings 'DeviceName=/dev/xvda,Ebs={VolumeSize=30,VolumeType=gp3,Encrypted=true}' \
  --user-data file:///tmp/runner-init.sh \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=tf-runner}]' \
  --query 'Instances[0].InstanceId' --output text)
echo "Instance: $IID"
echo "export IID=$IID BUCKET=$BUCKET RR=$AWS_REGION" >> ~/.bashrc   # RR = Region des Runners
```
- **t3.large (8 GB RAM):** Terraform startet bei 4 AWS-Providern und rund 1400 Ressourcen mehrere große Provider-Prozesse. Mit t3.small (2 GB) wird der Speicher knapp.
- Die letzte Zeile speichert `IID` und `BUCKET` in CloudShell, damit sie auch nach einem Timeout noch gesetzt sind.

### 1.6 Warten, bis SSM die Instanz sieht (ca. 2–3 Minuten)
```bash
until [ "$(aws ssm describe-instance-information --filters Key=InstanceIds,Values=$IID --query 'InstanceInformationList[0].PingStatus' --output text)" = "Online" ]; do
  echo "$(date +%T) warte auf SSM..."; sleep 15
done; echo "Runner ist online"
```

---

## Teil 2: Dateien übertragen (über einen S3-Bucket)

Die Dateien liegen schon in CloudShell. Der Runner holt sie über einen privaten S3-Bucket.

### 2.1 In CloudShell: Bucket anlegen und Dateien hochladen
```bash
aws s3 mb s3://$BUCKET --region eu-west-1
aws s3api put-public-access-block --bucket $BUCKET \
  --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
cd ~/swfw-cop-aws-2026
aws s3 cp terraform.tfvars   s3://$BUCKET/transfer/
aws s3 cp scm_creds.json     s3://$BUCKET/transfer/
aws s3 cp ~/.ssh/aws-lab.pub s3://$BUCKET/transfer/
[ -s terraform.tfstate ] && aws s3 cp terraform.tfstate s3://$BUCKET/transfer/ && echo "State übertragen"
```
- Neue Buckets sind standardmäßig verschlüsselt (SSE-S3). Der Public-Access-Block stellt zusätzlich sicher, dass nichts öffentlich wird.
- **State:** Ist das Lab vollständig abgebaut (`terraform state list | wc -l` ergibt 0), ist der State leer und wird nicht gebraucht. Existieren noch Ressourcen, muss der State mit. Danach **nur noch auf dem Runner** arbeiten, nicht mehr in CloudShell.

---

## Teil 3: Auf dem Runner arbeiten

### 3.1 Verbinden
**Aus CloudShell** (das Session-Manager-Plugin ist dort vorinstalliert):
```bash
aws ssm start-session --region $RR --target $IID
```
Oder in der **Konsole:** EC2 → Instances → `tf-runner` → **Connect** → Tab **Session Manager** → **Connect**.

Du bist dann als `ssm-user` angemeldet, mit `sh` als Shell. Zuerst:
```bash
bash -l
cd ~
```

### 3.2 tmux-Sitzung starten
```bash
tmux new -s tf
```
**Alles Weitere läuft in tmux.** Wichtige Tasten:

| Aktion | Tasten / Befehl |
|---|---|
| Sitzung verlassen, sie läuft weiter (detach) | `Strg+b`, dann `d` |
| Wieder verbinden (nach neuem `start-session`) | `tmux attach -t tf` |
| Hochscrollen | `Strg+b`, dann `[`, dann Pfeiltasten oder Bild↑. Beenden mit `q` |

### 3.3 Repo und Dateien holen
```bash
git clone https://github.com/spatscheider/swfw-cop-aws-2026.git
cd swfw-cop-aws-2026
BUCKET=tf-runner-$(aws sts get-caller-identity --query Account --output text)
aws s3 cp s3://$BUCKET/transfer/terraform.tfvars .
aws s3 cp s3://$BUCKET/transfer/scm_creds.json .
mkdir -p ~/.ssh && aws s3 cp s3://$BUCKET/transfer/aws-lab.pub ~/.ssh/
aws s3 cp s3://$BUCKET/transfer/terraform.tfstate . 2>/dev/null && echo "State übernommen"
chmod 600 scm_creds.json
sed -i '/^aws_profile/d' terraform.tfvars          # der Runner nutzt die Instanz-Rolle
grep -nE '^(name|ssh_key_file|scm_|region)' terraform.tfvars
aws sts get-caller-identity                        # muss assumed-role/tf-runner/... zeigen
```

### 3.4 Terraform ausführen
```bash
terraform init
terraform plan -out=tfplan 2>&1 | tee plan.log
grep -E '^Plan:' plan.log
terraform apply -parallelism=20 tfplan 2>&1 | tee apply.log
```
- Während das `apply` läuft, kannst du mit `Strg+b d` aussteigen, CloudShell oder den Browser schließen und später wieder verbinden:
  ```bash
  aws ssm start-session --region $RR --target $IID
  bash -l
  tmux attach -t tf
  ```
- Fehler nachträglich ansehen: `grep -A10 'Error:' ~/swfw-cop-aws-2026/apply.log | head -60`

### 3.5 State sichern (nach jedem `apply` oder `destroy`)
```bash
aws s3 cp terraform.tfstate s3://$BUCKET/state/terraform.tfstate
```
Optional kannst du das S3-Backend fest im Code einbauen (`backend "s3"`). Dann liegt der State automatisch im Bucket.

### 3.6 Secrets aus dem Transfer-Ordner löschen
Sobald die Dateien auf dem Runner sind:
```bash
aws s3 rm s3://$BUCKET/transfer/ --recursive
```

---

## Teil 4: Runner im Alltag

| Aktion | Befehl (CloudShell) |
|---|---|
| Stoppen (spart Kosten, Dateien bleiben) | `aws ec2 stop-instances --region $RR --instance-ids $IID` |
| Starten | `aws ec2 start-instances --region $RR --instance-ids $IID`, danach ca. 1–2 Minuten warten, bis SSM die Instanz wieder sieht |
| Verbinden | `aws ssm start-session --region $RR --target $IID` → `bash -l` → `tmux attach -t tf \|\| tmux new -s tf` → `cd ~/swfw-cop-aws-2026` |
| Status | `aws ec2 describe-instances --region $RR --instance-ids $IID --query 'Reservations[0].Instances[0].State.Name' --output text` |
| Runner suchen, wenn die Region unklar ist | `for r in eu-west-1 eu-central-1; do echo "$r: $(aws ec2 describe-instances --region $r --filters Name=tag:Name,Values=tf-runner --query 'Reservations[].Instances[].[InstanceId,State.Name]' --output text)"; done` |

- Nach einem Stop und Start ist die tmux-Sitzung weg. Repo, tfvars, State und Plugin-Cache bleiben auf dem Volume erhalten.
- **Stoppe den Runner nicht, während `apply` oder `destroy` läuft.**
- Session Manager hat eine eigene Inaktivitätsgrenze, Standard 20 Minuten. Sie lässt sich auf bis zu 60 Minuten erhöhen: Konsole → Systems Manager → Session Manager → **Preferences** → *Idle session timeout*. Wegen tmux spielt sie für laufende Befehle aber keine Rolle.

---

## Teil 5: Runner wieder entfernen

**Erst wenn das Lab abgebaut ist** (`terraform destroy` auf dem Runner, `terraform state list` ergibt 0):
```bash
# in CloudShell
aws ec2 terminate-instances --instance-ids $IID
aws ec2 wait instance-terminated --instance-ids $IID
aws ec2 delete-security-group --group-id $(aws ec2 describe-security-groups --filters Name=group-name,Values=tf-runner --query 'SecurityGroups[0].GroupId' --output text)
aws iam remove-role-from-instance-profile --instance-profile-name tf-runner --role-name tf-runner
aws iam delete-instance-profile --instance-profile-name tf-runner
aws iam detach-role-policy --role-name tf-runner --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
aws iam detach-role-policy --role-name tf-runner --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name tf-runner
aws s3 rb s3://$BUCKET --force        # löscht auch die State-Sicherung, vorher ggf. herunterladen
```
Die Default-VPC kann bleiben, sie kostet nichts. Wenn du sie löschen willst: zuerst Subnetze und Internet Gateway, dann die VPC, am einfachsten in der Konsole unter VPC → *Delete VPC*. Das löscht die abhängigen Objekte mit.

---

## Troubleshooting

| Problem | Lösung |
|---|---|
| `describe-instance-information` bleibt leer bzw. nicht `Online` | Hat die Instanz eine öffentliche IP? Ist das Instance Profile `tf-runner` angehängt? 2–3 Minuten warten. Notfalls die Instanz neu starten. |
| `start-session`: *TargetNotConnected* | Wie oben. Außerdem prüfen, ob die Instanz läuft (`running`). |
| `terraform: command not found` | Das Init-Skript ist noch nicht fertig. 1–2 Minuten warten, dann `bash -l`. Log: `sudo cat /var/log/cloud-init-output.log` |
| `AccessDenied` bei `create-role` | Euer Account verlangt für neue Rollen eine Permissions Boundary (siehe 1.2). |
| `sts get-caller-identity` zeigt keine `tf-runner`-Rolle | Die Instanz wurde ohne Instance Profile gestartet: `aws ec2 associate-iam-instance-profile --instance-id $IID --iam-instance-profile Name=tf-runner` |
| SSM-Sitzung: `terraform …` → „No state file was found“ | Die Sitzung startet in `sh` im Home-Verzeichnis. Zuerst `bash -l` und `cd ~/swfw-cop-aws-2026` |
| `tmux attach` in CloudShell → „sessions should be nested with care“ | Du bist noch in CloudShell, nicht auf dem Runner. CloudShell läuft selbst in tmux. Zuerst `aws ssm start-session …` |
| Speicher knapp oder Terraform wird beendet (`Killed`) | Auf einen größeren Instanztyp wechseln: Instanz stoppen, dann `aws ec2 modify-instance-attribute --instance-id $IID --instance-type t3.xlarge`, dann starten. |
