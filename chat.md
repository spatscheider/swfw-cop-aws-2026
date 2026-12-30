# Chat-Verlauf: swfw-cop-aws-2026 deployen (29.12.2026)

Zusammenfassung des Chats mit Claude Code zum Deployment des Labs im AWS-Firmen-Account mit Verwaltung über Strata Cloud Manager (SCM).
Account-ID, TSG-ID, öffentliche IPs und Secrets sind bewusst weggelassen.
Die bereinigte Schritt-für-Schritt-Anleitung steht in [Cop-aws-install.md](Cop-aws-install.md).

---

## 1. Was fehlt für das Deployment per SSO (Idira) und SCM?

**Frage:** Was muss ich am Projekt noch machen, damit ich es per SSO (Idira) im AWS-Firmen-Account deployen und die NGFWs mit meinem SCM-Tenant verwalten kann?

**Antwort (Kurzfassung):**
- **AWS:** SSO-Profil anlegen und `aws_profile` in der tfvars setzen. Rechte des Permission Sets prüfen (EC2/VPC, ELB/GWLB, Route53, SSM, Cloud WAN, TGW, **IAM-Rollen**). SCPs prüfen: Regionen eu-west-1/2/3 und **us-west-2** für die Cloud-WAN-API. VM-Series BYOL im Marketplace abonnieren. Quotas prüfen (EIPs, vCPUs). Pflicht-Tags und einen eindeutigen `name` setzen. Das SSO-Token läuft eventuell während eines langen `apply` ab.
- **SCM:** Service Account anlegen und `scm_creds.json` erstellen. Der Parent-Folder muss existieren. Bootstrap-Werte: Authcode (Deployment Profile mit SCM-Management) und Device-Certificate-PIN. `temp-import.tfx` enthält Folder-IDs des ursprünglichen Autors und darf nicht verwendet werden. Nach dem `apply` in SCM **Push Config** ausführen.
- **Windows-Problem:** `local-exec` mit `openssl … && chmod` läuft unter Windows in `cmd.exe` und schlägt fehl.
- `origin` zeigte auf das Original-Repo von rweglarz.

## 2. Code-Änderungen

**Umgesetzt** (Commit `c149f26`):
- `variables.tf`: neue Variablen `default_tags` (map) und `iam_permissions_boundary` (Standard `null`)
- `main.tf`: `default_tags` in allen 4 AWS-Providern
- `iam.tf`: `permissions_boundary` für beide IAM-Rollen
- `cwan-web-alb.tf`: `interpreter = ["bash", "-c"]` für den `local-exec`
- `terraform fmt` (kleine Formatierungsänderung in `scm-conn.tf`)
- `terraform.tfvars` als Vorlage angelegt (gitignored)

## 3. Git: Auf den eigenen Fork pushen

**Frage:** Wird der Commit auf meinen GitHub gepusht?
**Antwort:** Nein. `origin` zeigte auf `rweglarz/swfw-cop-aws-2026`. Umgestellt auf:
```
origin    https://github.com/spatscheider/swfw-cop-aws-2026.git   (eigener Fork)
upstream  https://github.com/rweglarz/swfw-cop-aws-2026.git       (Original)
```
Updates vom Original holen: `git fetch upstream && git merge upstream/main && git push`

## 4. SCM-Credentials

- `scm_creds.json` liegt im Projektordner (gitignored):
  ```json
  { "client_id": "<name>@<tsg>.iam.panserviceaccount.com", "client_secret": "...", "scope": "tsg_id:<tsg>" }
  ```
- Geprüft: Das JSON ist gültig, die Anmeldung bekommt ein Token, die Folder-API ist lesbar. Schreibrechte wurden nicht getestet.
- **SCM-Folder:** Der Folder `AWS` wurde unter `ngfw-shared` angelegt, neben `Azure`. `scm_parent_folder = "AWS"`. Terraform verwaltet diesen Folder nicht, er bleibt nach einem `destroy` bestehen.

## 5. Lizenz und Bootstrap

- **vCPUs:** 6 VM-Series-Firewalls (2× GWLB eu-west-1, 1× GWLB eu-west-2, 2× Conn eu-west-1, 1× Conn eu-west-2), jeweils m5.xlarge. Wegen `set-cores:2` reicht ein Deployment Profile mit **2 vCPUs pro Firewall** (6 Firewalls plus Reserve). Die DC-Firewall ist Linux und braucht keine Lizenz.
- **PIN:** CSP → Assets → Device Certificates → Generate Registration PIN. PIN ID und PIN Value kommen in die tfvars. Eine PIN reicht für alle Firewalls.

## 6. SSH-Key

- Empfehlung **RSA 4096**. Bei Ed25519 ist nicht sicher, ob die VM-Series-Firewalls ihn beim SSH-Login annehmen.
- PuTTYgen: Den Public Key im OpenSSH-Format speichern (`ssh-rsa AAAA…`), den Private Key über Conversions → Export OpenSSH key exportieren.
- Der Dateiname ist frei wählbar, verwendet wird `~/.ssh/aws-lab.pub`. Für SSH: `ssh -i ~/.ssh/aws-lab admin@<ip>`.

## 7. Prüfung der tfvars

Gefunden und behoben:
- `mgmt_ips`: Zwei IPs standen in einem Eintrag, das ist ungültiges HCL. Jetzt ist jede IP ein eigener Eintrag.
- `name = "stp-swfw-cop-aws-2026"` war zu lang: Die Target Group `<name>-web-backend` darf höchstens 32 Zeichen haben, also darf `name` **höchstens 20 Zeichen** haben.
- `name = "stp-CoP"`: Empfehlung, nur Kleinbuchstaben zu verwenden. Route53 speichert Zonennamen klein (`<name>.internal`), sonst gibt es möglicherweise Dauer-Unterschiede im Plan.

## 8. AWS-Zugang: SSO funktioniert nicht

- `aws configure sso` mit `https://signin.aws.amazon.com/saml` → `Invalid start url provided`.
- **Ursache:** Idira nutzt eine **SAML-Föderation** direkt auf eine IAM-Rolle, kein IAM Identity Center. `aws configure sso` braucht eine URL der Form `https://<…>.awsapps.com/start`.
- Bei „registration scopes“ hätte man nur Enter drücken müssen.
- Alternativen: saml2aws (Browser-Provider) oder **AWS CloudShell**.
- **Entscheidung: Deployment aus der AWS CloudShell**, ohne Code-Änderung.

## 9. Lokaler Testlauf ohne AWS-Profil

`terraform plan` lokal ohne Zugangsdaten: nur die Fehler `No valid credential sources found` (4 Provider). Keine Syntax- oder Typfehler, `init` funktioniert.

## 10. CloudShell-Ablauf

1. Terraform 1.17.3 nach `~/bin` installieren.
2. `git clone https://github.com/spatscheider/swfw-cop-aws-2026.git` (Commit `c149f26` ist vorhanden).
3. `terraform.tfvars`, `scm_creds.json` und `aws-lab.pub` über **Actions → Upload file** hochladen. **Nicht** den privaten Schlüssel.
4. `aws_profile` aus der tfvars löschen.
5. `export TF_PLUGIN_CACHE_DIR=/tmp/tf-cache` (das Home-Verzeichnis hat nur 1 GB), dann `terraform init`.

**Beobachtungen:**
- `init` lädt Module von `rweglarz/c-aws`, `rweglarz/terraform-aws-swfw-modules` (Branch `fix-ec2-eip`) und `PaloAltoNetworks/terraform-aws-swfw-modules`. Das ist normal, die Quellen sind im Code fest eingetragen.
- Zwei Befehle in einer Zeile eingefügt (`terraform plan -out=tfplangit -C … -v`) → nur die Terraform-Version wurde ausgegeben.
- **Plan erfolgreich:** `Plan: 1384 to add, 0 to change, 0 to destroy.`
- Warnung `Value is base64 encoded`: harmlos, aber Authcode und PIN stehen im Klartext im State.

## 11. Erstes `apply` und Abbruch

- CloudShell hat die Sitzung wegen Inaktivität beendet (nach etwa 20–30 Minuten ohne Tastatureingabe). Bis dahin waren 654 Ressourcen angelegt, mit dem Namen `stp-CoP`.
- Neues `apply` mit dem alten Plan → `Saved plan is stale`. Nach einem Abbruch immer einen neuen Plan erstellen.
- Fehler beim weiteren `apply`:

| Fehler | Ursache | Lösung |
|---|---|---|
| `OptInRequired` (RunInstances) | VM-Series BYOL nicht abonniert | Marketplace: `https://aws.amazon.com/marketplace/pp?sku=6njl1pau431dv1qxipg63mvah` → Subscribe / Accept Terms |
| `VpcLimitExceeded`, `InternetGatewayLimitExceeded` | Limit 5 VPCs pro Region. Das Lab braucht 15 (region1), 7 (region2), 3 (region3) | Quota-Erhöhung: VPC `L-F678F1CE` (eu-west-1 → 20, eu-west-2 → 10), EIP `L-0263D0A3` (eu-west-1 → 15, eu-west-2 → 10) |
| `already attached to Core Network` (8×) | VPC-Attachments wurden beim Timeout angelegt, stehen aber nicht im State | Mit `terraform import` in den State übernehmen (Skript in Abschnitt 12) |

- Bestand: Alle vorhandenen VPCs gehören zum Lab, es gibt weder fremde noch Default-VPCs.
- Antrag für VPC-Quota eu-west-1 → 20: `PENDING`. Alle Limits zeigten danach noch 5.
- **Empfehlung:** Den Namen nicht mehr ändern, solange Ressourcen mit `stp-CoP` existieren. Sonst würde Terraform alles neu bauen.

## 12. Entscheidung: Alles abbauen, Quotas prüfen, neu starten

**Schritt 1: Die verwaisten Attachments importieren** (vor dem Destroy, sonst blockieren sie das Löschen der Core Network und der VPCs):
```bash
cd ~/swfw-cop-aws-2026
CN=<core-network-id>
ACC=$(aws sts get-caller-identity --query Account --output text)
while read addr region vpc; do
  id=$(aws networkmanager list-attachments --region us-west-2 --core-network-id $CN --attachment-type VPC \
       --query "Attachments[?ResourceArn=='arn:aws:ec2:${region}:${ACC}:vpc/${vpc}'].AttachmentId | [0]" --output text)
  [[ "$id" == attachment-* ]] && terraform import -input=false "$addr" "$id" | tail -1 || echo "FEHLT $addr"
done <<'EOF'
<terraform-adresse> <region> <vpc-id>
...
EOF
```

**Schritt 2: Abbauen**
```bash
terraform destroy -parallelism=20 2>&1 | tee destroy.log
```

**Schritt 3: Prüfen, ob alles weg ist**
```bash
terraform state list | wc -l
for r in eu-west-1 eu-west-2 eu-west-3; do echo "$r: $(aws ec2 describe-vpcs --region $r --query 'length(Vpcs)')"; done
aws networkmanager list-core-networks --region us-west-2 --query 'CoreNetworks[].[CoreNetworkId,State]' --output text
```

**Schritt 4: Quotas in allen EU-Regionen prüfen**
```bash
q() { aws service-quotas get-service-quota --region $1 --service-code $2 --quota-code $3 --query 'Quota.Value' --output text 2>/dev/null || echo "-"; }
printf "%-14s %10s %6s %6s\n" REGION "VPC(used/max)" EIP vCPU
for r in eu-central-1 eu-central-2 eu-north-1 eu-south-1 eu-south-2 eu-west-1 eu-west-2 eu-west-3; do
  used=$(aws ec2 describe-vpcs --region $r --query 'length(Vpcs)' --output text 2>/dev/null) || { printf "%-14s gesperrt/nicht aktiviert\n" $r; continue; }
  printf "%-14s %10s %6s %6s\n" $r "$used/$(q $r vpc L-F678F1CE)" "$(q $r ec2 L-0263D0A3)" "$(q $r ec2 L-1216C47A)"
done
```

| Rolle | VPCs | EIPs | vCPUs (ca.) |
|---|---|---|---|
| `region1` | 15 | ~10–15 | 32+ |
| `region2` | 7 | ~6–10 | 16+ |
| `region3` | 3 | 1–2 | 4+ |

**Hinweis:** Das Standardlimit von 5 VPCs gilt in jeder Region. Für `region1` ist eine Quota-Erhöhung deshalb praktisch immer nötig. Eine andere Region hilft nur, wenn dort das Limit schon angehoben wurde.

**Danach:** Regionen wählen und in der tfvars `region1`, `region2` und `region3` sowie `name = "stp-cop"` setzen. Neu deployen, sobald die Quotas genehmigt sind und das Marketplace-Abo aktiv ist.

---

## 13. Aufräumen erledigt

- `terraform import` der Attachments schlug fehl (`Invalid for_each argument`): Nach dem Teil-Destroy kannte Terraform viele Werte nicht mehr.
- **Lösung:** Die 8 Attachments direkt per `aws networkmanager delete-attachment --region us-west-2 --attachment-id …` gelöscht, danach `terraform destroy` → `Destroy complete! Resources: 23 destroyed.` (Core Network und Global Network inklusive).
- Nach einem CloudShell-Neustart ist `/tmp` leer, also auch der Provider-Cache. Dann zuerst `terraform init` ausführen. Der `TF_PLUGIN_CACHE_DIR`-Export steht jetzt in `~/.bashrc`.
- SCM geprüft: keine `stp-*`-Folder oder -Snippets mehr übrig, der Folder `AWS` existiert weiter.
- Quotas: VPC eu-west-1 = 20, eu-west-2 = 10 genehmigt. eu-west-3 = 5 reicht. Bei eu-west-1/2/3 bleiben. eu-central-2 und eu-south-1/2 sind gesperrt.
- Als Alternativen dokumentiert: [plan-b.md](plan-b.md) (Credentials lokal nutzen) und [plan-c.md](plan-c.md) (EC2-Runner mit SSM und tmux).

## Offene Punkte

- [x] Attachments gelöscht, `terraform destroy` vollständig
- [x] Quota-Tabelle ausgewertet, Regionen bleiben eu-west-1/2/3
- [x] VPC-Quotas genehmigt
- [ ] EIP-Quotas genehmigt (eu-west-1 → 15, eu-west-2 → 10)
- [ ] Marketplace-Abo VM-Series BYOL aktiv
- [ ] `name = "stp-cop"` (klein) für den Neustart
- [ ] Laufzeitumgebung wählen: CloudShell (Tab aktiv halten) oder Plan C (EC2-Runner)
- [ ] Neues Deployment
- [ ] SCM: Firewalls erscheinen, dann Push Config
- [ ] `Cop-aws-install.md` mit dem finalen funktionierenden Ablauf aktualisieren
