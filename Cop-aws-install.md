# Installation: swfw-cop-aws-2026 im AWS-Firmen-Account mit SCM-Management

Anleitung zum Deployment des Labs (Cloud WAN, TGW, VM-Series mit Verwaltung durch Strata Cloud Manager) aus der **AWS CloudShell**.
CloudShell wird verwendet, weil der AWS-Zugang über Idira (SAML) läuft und lokal kein AWS-CLI-Profil zur Verfügung steht.
`aws configure sso` funktioniert nicht: Die Idira-Anmeldung landet auf `signin.aws.amazon.com/saml`, das ist kein IAM Identity Center.

> **Stand (30.12.2026): Das Lab läuft vollständig.** Deployt, alle 6 Firewalls in SCM verbunden und gepusht, Funktionstests bestanden.
>
> **Wichtig:** Das `apply` mit rund 1400 Ressourcen dauert über eine Stunde und **überlebt das CloudShell-Timeout nicht**.
> Für `apply` und `destroy` deshalb den **EC2-Runner aus [plan-c.md](plan-c.md)** verwenden. CloudShell dient dann nur als Sprungbrett.
> Teil 0–3 (Voraussetzungen und Prüfungen) gelten unverändert. Den vollständigen Verlauf mit allen Stolpersteinen enthält [steps.md](steps.md) (englisch).

---

## Übersicht

| Teil | Inhalt |
|---|---|
| 0 | Einmalige Voraussetzungen (CSP, SCM, SSH-Key) |
| 1 | Lokal vorbereiten (Windows) |
| 2 | CloudShell einrichten |
| 3 | Prüfungen vor dem Deployment |
| 4 | Plan und Deployment |
| 5 | Firewalls in SCM |
| 6 | Abbauen |
| 7 | Troubleshooting |

---

## Teil 0: Einmalige Voraussetzungen

### 0.1 SCM-Service-Account
1. In SCM unter **Settings → Identity & Access → Service Accounts** einen Service Account anlegen.
2. Client ID und Secret sofort kopieren, das Secret wird nur einmal angezeigt.
3. Dem Account auf der Tenant-TSG die Rolle **Superuser** oder **Network Administrator** geben.
4. Im Projektordner `scm_creds.json` anlegen. Die Datei ist in `.gitignore` und darf nicht committet werden:
   ```json
   {
     "client_id": "<name>@<tsg_id>.iam.panserviceaccount.com",
     "client_secret": "<secret>",
     "scope": "tsg_id:<tsg_id>"
   }
   ```

### 0.2 SCM-Folder-Struktur
Der Folder aus `scm_parent_folder` muss vorher existieren. Terraform legt darunter seine eigenen Folder an:
```
All
└── ngfw-shared
    ├── Azure
    └── AWS                              ← scm_parent_folder (manuell angelegt, nicht von Terraform verwaltet)
        └── <name>                       ← Regeln, Adressen
            ├── <name>-eu-west-1-gwlb
            ├── <name>-eu-west-2-gwlb
            ├── <name>-eu-west-1-conn    (darunter je ein Folder pro Firewall)
            └── <name>-eu-west-2-conn
```

### 0.3 Lizenz (CSP, Deployment Profile)
Im Customer Support Portal ein VM-Series-Deployment-Profile anlegen:
- **2 vCPUs pro Firewall.** Passt zu `set-cores:2` in den Bootstrap-Optionen. Bei 4 vCPUs muss dort `set-cores:4` stehen.
- Verwaltung über **Strata Cloud Manager**.
- Mindestens **6 Firewalls**, besser 7–8 als Reserve für Rebuilds.

| Modul | Anzahl | Instanz |
|---|---|---|
| `fw_region1` (GWLB, eu-west-1) | 2 | m5.xlarge |
| `fw_region2` (GWLB, eu-west-2) | 1 | m5.xlarge |
| `conn_fw_region1` (VPN/Connect, eu-west-1) | 2 | m5.xlarge |
| `conn_fw_region2` (VPN/Connect, eu-west-2) | 1 | m5.xlarge |

Die DC-Firewall (`dc_fw`) ist eine Linux-VM und braucht keine Lizenz.

Den **Authcode** des Profils in `terraform.tfvars` eintragen.

### 0.4 Device-Certificate-PIN
1. CSP → **Assets → Device Certificates → Generate Registration PIN**
2. Gültigkeit wählen, z. B. 3–6 Monate.
3. **PIN ID** und **PIN Value** in `terraform.tfvars` eintragen. Eine PIN reicht für alle Firewalls.

### 0.5 SSH-Key
Am besten RSA 4096. Name und Pfad sind frei wählbar, Terraform braucht nur den öffentlichen Schlüssel:
```
ssh-keygen -t rsa -b 4096 -f ~/.ssh/aws-lab
```
Wenn du PuTTYgen nutzt: den Public Key im **OpenSSH-Format** speichern (Feld „Public key for pasting into OpenSSH authorized_keys file“, eine Zeile `ssh-rsa AAAA…`). Den Private Key über **Conversions → Export OpenSSH key** exportieren.

Für den SSH-Login mit eigenem Dateinamen: `ssh -i ~/.ssh/aws-lab admin@<ip>`

### 0.6 `terraform.tfvars`
Die Datei ist in `.gitignore`. Vorlage:
```hcl
name              = "stp-cop"         # max. 20 Zeichen, nur Kleinbuchstaben (siehe Troubleshooting)
aws_profile       = "<profil>"        # in CloudShell löschen (siehe Schritt 8)
scm_auth_file     = "scm_creds.json"
scm_parent_folder = "AWS"
ssh_key_file      = "~/.ssh/aws-lab.pub"

default_tags = {
  # Owner      = "..."
  # CostCenter = "..."
}

# iam_permissions_boundary = "arn:aws:iam::<account>:policy/<boundary>"

mgmt_ips = [
  { cidr = "<public-ip-1>/32", description = "..." },
  { cidr = "<public-ip-2>/32", description = "..." },
]

bootstrap_options = {
  common = {
    type                        = "dhcp-client"
    dhcp-accept-server-hostname = "no"
    panorama-server             = "cloud"

    authcodes                             = "<authcode>"
    vm-series-auto-registration-pin-id    = "<pin-id>"
    vm-series-auto-registration-pin-value = "<pin-value>"
  }
  gwlb = {
    plugin-op-commands  = "aws-gwlb-inspect:enable,advance-routing:enable,set-cores:2"
    mgmt-interface-swap = "enable"
  }
  conn = {
    plugin-op-commands = "advance-routing:enable,set-cores:2"
  }
}
```
- `mgmt_ips`: Nur diese IPs dürfen auf die Firewall-Verwaltung und die Jumphosts zugreifen. **Jede IP ist ein eigener Eintrag.**
- `default_tags` und `iam_permissions_boundary`: Nur nötig, wenn der Firmen-Account das verlangt.

---

## Teil 1: Lokal vorbereiten (Windows)

**1.** In `terraform.tfvars` prüfen, ob `name` klein geschrieben ist, z. B. `stp-cop`.

**2.** Diese drei Dateien zum Hochladen bereitlegen:
- `C:\Users\stp\Documents\GitHub\swfw-cop-aws-2026\terraform.tfvars`
- `C:\Users\stp\Documents\GitHub\swfw-cop-aws-2026\scm_creds.json`
- `C:\Users\stp\.ssh\aws-lab.pub`

---

## Teil 2: CloudShell einrichten

**3.** Über die Idira-Kachel in die AWS-Konsole einloggen. Oben rechts die Region **Europe (Ireland) eu-west-1** wählen.

**4.** CloudShell öffnen: Symbol `>_` oben in der Leiste oder unten links.

**5.** Terraform installieren:
```bash
mkdir -p ~/bin && cd /tmp
curl -sLO https://releases.hashicorp.com/terraform/1.17.3/terraform_1.17.3_linux_amd64.zip
unzip -o terraform_1.17.3_linux_amd64.zip -d ~/bin
terraform version
```

**6.** Das Repo vom Fork holen und den Stand prüfen:
```bash
cd ~ && git clone https://github.com/spatscheider/swfw-cop-aws-2026.git
git -C ~/swfw-cop-aws-2026 log --oneline -1
```
Ausgegeben werden muss mindestens der Commit `c149f26 add default tags, iam permissions boundary and windows local-exec fix`.

**7.** Die drei Dateien hochladen, die nicht im Repo sind: **Actions → Upload file**, einmal pro Datei. Sie landen in `~`.

| Datei | Speicherort auf dem PC |
|---|---|
| `terraform.tfvars` | `C:\Users\stp\Documents\GitHub\swfw-cop-aws-2026\` |
| `scm_creds.json` | `C:\Users\stp\Documents\GitHub\swfw-cop-aws-2026\` |
| `aws-lab.pub` | `C:\Users\stp\.ssh\` |

- **Nur `aws-lab.pub` hochladen, nicht `aws-lab` ohne Endung.** Das ist der private Schlüssel.
- `.ssh` ist im Windows-Dateidialog unter Umständen ausgeblendet. Dann `%USERPROFILE%\.ssh` in die Adresszeile des Dialogs eintippen.

**8.** Die Dateien an ihren Platz bringen und die tfvars anpassen:
```bash
cd ~/swfw-cop-aws-2026
mv ~/terraform.tfvars ~/scm_creds.json .
mkdir -p ~/.ssh && mv ~/aws-lab.pub ~/.ssh/
chmod 600 scm_creds.json
sed -i '/^aws_profile/d' terraform.tfvars
sed -i 's/^name .*/name              = "stp-cop"/' terraform.tfvars
grep -nE '^(name|ssh_key_file|scm_)' terraform.tfvars
```
- Die Zeile `aws_profile` wird gelöscht, weil CloudShell automatisch die Rechte der Konsolen-Sitzung nutzt.
- Der `name` wird auf Kleinbuchstaben gesetzt (siehe Troubleshooting, DNS-Zone). Lokal auf dem PC denselben Namen eintragen.

**9.** Prüfen, ob die AWS-Zugangsdaten da sind:
```bash
aws sts get-caller-identity
```

---

## Teil 3: Prüfungen vor dem Deployment

**10. Marketplace:** Konsole → **AWS Marketplace → Manage subscriptions**. Dort muss „VM-Series Next-Generation Firewall (BYOL)“ stehen. Falls nicht: im Marketplace danach suchen und auf **Subscribe** klicken. Das kostet nichts, weil BYOL.

**11. Quotas:**
```bash
for r in eu-west-1 eu-west-2; do
  echo "== $r"
  aws service-quotas get-service-quota --region $r --service-code ec2 --quota-code L-0263D0A3 --query 'Quota.[QuotaName,Value]' --output text
  aws service-quotas get-service-quota --region $r --service-code ec2 --quota-code L-1216C47A --query 'Quota.[QuotaName,Value]' --output text
done
```
- **Elastic IPs:** Standard sind 5. Für eu-west-1 eine Erhöhung auf 15 beantragen (Konsole → Service Quotas).
- **vCPUs** („Running On-Demand Standard instances“): mindestens 32 in eu-west-1 und 16 in eu-west-2. Die Werte sind geschätzt.

**12. Rechte und SCPs:** Die Rolle muss unter anderem das hier dürfen:
- EC2/VPC, ELB/GWLB, Route53, SSM, Transit Gateway
- **Cloud WAN (`networkmanager:*`).** Die API läuft immer über **us-west-2**. Ein SCP, der Nicht-EU-Regionen verbietet, blockiert das.
- **IAM-Rollen und Instance Profiles anlegen.** Ist dafür eine Permissions Boundary vorgeschrieben, `iam_permissions_boundary` in der tfvars setzen.

---

## Teil 4: Plan und Deployment

**13.** Init und Plan. Der Provider-Cache kommt nach `/tmp`, weil das Home-Verzeichnis nur 1 GB hat:
```bash
cd ~/swfw-cop-aws-2026
export TF_PLUGIN_CACHE_DIR=/tmp/tf-cache && mkdir -p $TF_PLUGIN_CACHE_DIR
terraform init
terraform plan -out=tfplan
```
- **Jeden Befehl einzeln in eine eigene Zeile einfügen.** Landen beim Kopieren zwei Befehle in einer Zeile, läuft der Plan nicht. Bei `… -out=tfplangit -C … -v` gibt Terraform zum Beispiel nur seine Version aus.
- `terraform init` lädt Module aus `github.com/rweglarz/…` und `github.com/PaloAltoNetworks/…`. Das ist so gewollt, die Modul-Quellen sind im Code fest eingetragen. Der Projektcode selbst kommt vom Fork.
- Erwartetes Ergebnis: `Plan: 1384 to add, 0 to change, 0 to destroy.` und `Saved the plan to: tfplan`.
- Die Warnung `Value is base64 encoded` (4×, aus dem VM-Series-Modul) ist harmlos. Sie bedeutet aber, dass Authcode und PIN im Klartext im State stehen. `terraform.tfstate` deshalb vertraulich behandeln und nie committen.
- In `tags_all` sollten die Pflicht-Tags auftauchen, falls der Account welche verlangt. Ohne `default_tags` steht dort nur `Name`.

**14.** Deployen:
```bash
terraform apply tfplan
```
- Bei rund 1400 Ressourcen dauert das **eine Stunde oder länger**, Cloud WAN ist der langsamste Teil.
- **Den Browser-Tab offen lassen und alle 10–15 Minuten eine Taste in CloudShell drücken.** Sonst beendet CloudShell die Sitzung nach etwa 20–30 Minuten Inaktivität.
- Wenn es abbricht: `aws sts get-caller-identity`, dann noch einmal `terraform apply`. Terraform macht da weiter, wo es aufgehört hat.

**15. State sichern:** Nach dem `apply` über **Actions → Download file** die Datei `swfw-cop-aws-2026/terraform.tfstate` herunterladen.
Ohne State kann Terraform das Lab nicht mehr abbauen. CloudShell löscht die Daten im Home-Verzeichnis nach 120 Tagen ohne Nutzung.

---

## Teil 5: Firewalls in SCM

**16.** Die Firewalls bootstrappen, lizenzieren sich und holen sich ihr Device Certificate. Das dauert etwa 15–20 Minuten.
Ob die Lizenz geklappt hat, zeigt die Konsolenausgabe einer Firewall, ohne SSH:
```bash
aws ec2 get-console-output --region eu-west-1 --instance-id <fw-instance-id> --latest --output text | grep -iE 'licen|bootstrap|error'
```
Erwartet wird `Successfully installed license key using authcode …`.

**17. Die Seriennummern dem SCM-Tenant zuordnen.** Ohne diesen Schritt tauchen die Firewalls **nie** in SCM auf, auch wenn die Lizenz in Ordnung ist:
SCM → **System Settings → Device Associations** → die 6 Seriennummern hinzufügen.
Danach erscheinen sie innerhalb weniger Minuten als `connected`. Über den Bootstrap-Wert `dgname` landet jede automatisch in ihrem Folder unter `ngfw-shared/AWS/<name>`.

**18.** Vor dem ersten Push prüfen, was aus den höheren Foldern (`All`, `ngfw-shared`, `AWS`) vererbt wird: *Device Setup → Management Interface, DNS/NTP, Service Routes*. Dort darf nichts Home-Lab-Spezifisches stehen, also keine statische Management-IP und keine internen DNS-Server.

**19.** **Push Config**, zuerst auf **eine** Firewall. Danach prüfen, ob sie verbunden bleibt, und dann die restlichen 5 pushen. Terraform legt die Konfiguration nur als Kandidat an. Erst nach dem Push bekommen die Firewalls Interfaces, Routing, VPN und Regeln.
Hinweis: SCM überschreibt die per Bootstrap gesetzten Hostnamen (`PA-VM` bzw. Seriennummer). Wer das ändern will, setzt den Hostnamen in SCM pro Gerät.

**20.** Funktionstests:
- GWLB-Targets `healthy`: `aws elbv2 describe-target-health …`
- Die DC-Route `10.9.0.0/16` steht in der Cloud-WAN-Routentabelle (`aws networkmanager get-network-routes --region us-west-2 …`)
- Ping von einer Test-VM zum DC-Host `10.9.1.10` (per `aws ssm send-command`)
- Internet nur aus Segment **dev**, z. B. `dev16`. Prod hat per Design keinen Internet-Ausgang.

**21.** Outputs anzeigen (Jumphost-IPs, Firewall-IPs, Web-URL):
```bash
terraform output
```

---

## Teil 6: Abbauen

```bash
cd ~/swfw-cop-aws-2026
terraform destroy
```
Das Lab kostet laufend Geld: 6 Firewalls, Cloud WAN, NAT-Gateways, Load Balancer. Bau es ab, wenn du es nicht brauchst.
Den SCM-Folder `AWS` verwaltet Terraform nicht, er bleibt nach dem `destroy` bestehen.

---

## Teil 7: Troubleshooting

| Problem | Ursache / Lösung |
|---|---|
| `aws configure sso`: *Invalid start url* | Die URL muss die Form `https://<…>.awsapps.com/start` haben. `signin.aws.amazon.com/saml` heißt SAML-Föderation ohne Identity Center. Dann CloudShell oder saml2aws verwenden. Bei „registration scopes“ nur Enter drücken. |
| `aws configure sso`: Start-URL `awsapps.com/start` ohne Präfix | Die URL braucht `https://` und den firmenspezifischen Teil, z. B. `https://d-1234567890.awsapps.com/start`. |
| `terraform plan` gibt nur die Version aus | Zwei Befehle sind in einer Zeile gelandet. Jeden Befehl einzeln ausführen. |
| `init` lädt Module von rweglarz statt vom eigenen Fork | Kein Fehler: Die Modul-Quellen sind im Code fest eingetragen. Das Firewall-Modul hängt am Branch `fix-ec2-eip` (keine feste Version). Für langlebige Deployments forken und auf einen Commit pinnen. |
| `No valid credential sources found` | Keine AWS-Zugangsdaten. In CloudShell: Konsolen-Sitzung abgelaufen, neu einloggen. Lokal: `aws_profile` falsch oder nicht angemeldet. |
| Target-Group-Name zu lang | `name` darf höchstens 20 Zeichen haben (`<name>-web-backend` ≤ 32 Zeichen). |
| Plan will die DNS-Zone bei jedem Lauf ersetzen | `name` enthält Großbuchstaben. Route53 speichert Zonennamen klein, deshalb nur Kleinbuchstaben verwenden. |
| Fehler bei `openssl … chmod` (local-exec) | Der Provisioner läuft über `bash -c`. Unter Windows muss Git Bash im PATH sein. In CloudShell funktioniert es ohne Weiteres. |
| `AddressLimitExceeded` | Elastic-IP-Quota zu niedrig, siehe Schritt 11. |
| `OptInRequired` / Marketplace-Fehler | VM-Series BYOL nicht abonniert, siehe Schritt 10. |
| `AccessDenied` bei IAM | Permission Set erlaubt keine IAM-Rollen oder verlangt eine Boundary, siehe `iam_permissions_boundary`. |
| Firewalls erscheinen nicht in SCM, obwohl die Lizenz installiert ist | Seriennummern nicht dem Tenant zugeordnet → SCM → System Settings → **Device Associations** |
| CloudShell bricht das `apply` ab | Das Inaktivitäts-Timeout lässt sich nicht ändern → EC2-Runner ([plan-c.md](plan-c.md)) |
| `prod`-VM kommt nicht ins Internet | So vorgesehen: nur Segment `dev` hat `send-to security` |
| SCM 403 beim Apply | Dem Service Account fehlt die Schreibrolle auf der TSG. |
| Firewalls erscheinen nicht in SCM | Authcode oder Deployment Profile nicht für SCM aktiviert, PIN abgelaufen oder falsch, oder Firewall-Management ohne Internetzugang. |
