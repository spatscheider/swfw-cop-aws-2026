# Plan B: Terraform vom PC aus mit temporären AWS-Credentials aus der Idira-Sitzung

**Ziel:** Nach dem Idira-Login die temporären Zugangsdaten der Sitzung holen und lokal auf dem PC verwenden.
Dann läuft `terraform apply` ohne die Timeouts von CloudShell.

---

## Wohin mit den Credentials? Ins AWS-Profil, nicht in die `terraform.tfvars`

> `<aws-profile>` steht für den Profilnamen aus `aws_profile` in deiner `terraform.tfvars`.

Empfehlung: die Credentials im **AWS-Profil** `<aws-profile>` speichern (`~/.aws/credentials`), nicht in der `terraform.tfvars`.

- `terraform.tfvars` enthält schon `aws_profile = "<aws-profile>"`. Der AWS-Provider liest das Profil ohne Code-Änderung.
- Für Credentials in der tfvars müssten alle 4 AWS-Provider in `main.tf` um `access_key`, `secret_key` und `token` erweitert werden. Außerdem lägen die Admin-Credentials dann in einer Datei, die man leicht hochlädt oder herumschickt.
- Läuft die Sitzung ab, überschreibst du einfach das Profil.

> **Achtung:** Das sind Credentials der Rolle `sso_admin`, also mit Admin-Rechten.
> Nicht committen, nicht in Chats oder Tickets einfügen, nach dem Lab löschen (siehe Aufräumen).
> Prüfe vorher, ob das Auslesen von Sitzungs-Credentials nach euren Firmenrichtlinien erlaubt ist.

---

## Variante 1: Aus CloudShell exportieren (einfach, aber kurzlebig)

CloudShell hat die Credentials der Konsolen-Sitzung bereits. Die AWS CLI kann sie ausgeben.

**In CloudShell:**
```bash
aws configure export-credentials --format env-no-export
```
Die Ausgabe sieht so aus:
```
AWS_ACCESS_KEY_ID=ASIA...
AWS_SECRET_ACCESS_KEY=...
AWS_SESSION_TOKEN=...
AWS_CREDENTIAL_EXPIRATION=2026-12-29T15:12:00+00:00
```

**Auf dem PC (PowerShell)** die drei Werte ins Profil schreiben:
```powershell
aws configure set aws_access_key_id     "ASIA..."  --profile <aws-profile>
aws configure set aws_secret_access_key "..."      --profile <aws-profile>
aws configure set aws_session_token     "..."      --profile <aws-profile>
aws configure set region                eu-west-1  --profile <aws-profile>
aws sts get-caller-identity --profile <aws-profile>
```

**Einschränkung:** Diese Credentials laufen oft schon nach **15–60 Minuten** ab, die genaue Zeit steht in `AWS_CREDENTIAL_EXPIRATION`. Für ein `apply` von über einer Stunde reicht das meist nicht. Gut eignet sich die Variante für `plan`, kurze Prüfungen und `destroy` in Etappen.

---

## Variante 2: SAML-Assertion aus dem Browser (empfohlen, bis zu 12 h)

Beim Idira-Login schickt der Browser eine SAML-Assertion an AWS. Mit ihr kann man sich per CLI eigene Credentials holen, mit **frei wählbarer Laufzeit** bis zur maximalen Sitzungsdauer der Rolle (1–12 h).

### Schritt 1: Die SAML-Assertion abgreifen
1. Im Browser (Chrome oder Edge) **F12** drücken, Tab **Network** öffnen, das Häkchen bei **Preserve log** setzen.
2. In Idira die AWS-Kachel anklicken und, falls gefragt, die Rolle wählen.
3. In der Network-Liste nach `saml` filtern und den **POST**-Request an `https://signin.aws.amazon.com/saml` anklicken.
4. Im Tab **Payload** steht unter *Form Data* der Wert **`SAMLResponse`**. Auf *view decoded* bzw. *view parsed* schalten und den kompletten Wert kopieren. Er ist sehr lang und beginnt meist mit `PHNhbWxwOlJlc3BvbnNl…`.
5. Den Wert speichern unter `C:\Users\stp\saml.txt`. **Nicht** im Repo-Ordner ablegen.

> Die Assertion gilt nur etwa **5 Minuten**. Schritt 2 und 3 also direkt danach ausführen.

### Schritt 2: Rollen-ARN und IdP-ARN auslesen (einmalig)
```powershell
$xml = [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String((Get-Content $HOME\saml.txt -Raw).Trim()))
[regex]::Matches($xml, 'arn:aws:iam::\d+:(role|saml-provider)/[^<,]+') | ForEach-Object Value | Sort-Object -Unique
```
Das liefert zwei ARNs:
- `arn:aws:iam::<account>:role/sso_admin` → **Rolle**
- `arn:aws:iam::<account>:saml-provider/<name>` → **Principal (IdP)**

Die beiden ARNs ändern sich nicht. Trag sie einmal im Skript unten ein.

### Schritt 3: Credentials holen und ins Profil schreiben

Das Skript speicherst du z. B. als `C:\Users\stp\aws-saml-login.ps1`. **Nicht** im Repo-Ordner ablegen.
```powershell
# aws-saml-login.ps1 - temporäre Credentials aus der Idira-SAML-Assertion
param([int]$Hours = 8)

$RoleArn      = "arn:aws:iam::<account>:role/sso_admin"         # aus Schritt 2
$PrincipalArn = "arn:aws:iam::<account>:saml-provider/<name>"   # aus Schritt 2
$Profile      = "<aws-profile>"
$SamlFile     = "$HOME\saml.txt"

$assertion = (Get-Content $SamlFile -Raw).Trim()
foreach ($h in @($Hours, 4, 1)) {
    $json = aws sts assume-role-with-saml --role-arn $RoleArn --principal-arn $PrincipalArn `
              --saml-assertion $assertion --duration-seconds ($h * 3600) --output json 2>$null
    if ($LASTEXITCODE -eq 0) { break }
    Write-Host "$h h nicht erlaubt, versuche kürzer..."
}
if ($LASTEXITCODE -ne 0) { Write-Error "assume-role-with-saml fehlgeschlagen (Assertion abgelaufen? > 5 min)"; exit 1 }

$c = ($json | ConvertFrom-Json).Credentials
aws configure set aws_access_key_id     $c.AccessKeyId     --profile $Profile
aws configure set aws_secret_access_key $c.SecretAccessKey --profile $Profile
aws configure set aws_session_token     $c.SessionToken    --profile $Profile
aws configure set region                eu-west-1          --profile $Profile
Remove-Item $SamlFile    # die Assertion wird nicht mehr gebraucht
Write-Host "OK - gültig bis $($c.Expiration) (UTC)"
aws sts get-caller-identity --profile $Profile
```
Ausführen:
```powershell
powershell -ExecutionPolicy Bypass -File $HOME\aws-saml-login.ps1 -Hours 8
```
- Das Skript versucht zuerst 8 h, dann 4 h, dann 1 h. Wie lange es maximal geht, legt die Rolle fest (*Maximum session duration* der Rolle `sso_admin` in IAM). Mit `sso_admin` kannst du den Wert selbst nachsehen:
  ```bash
  aws iam get-role --role-name sso_admin --query 'Role.MaxSessionDuration'
  ```
  Steht dort 3600 (1 h), lässt er sich nur über die Rolle erhöhen. Das ist Sache des Cloud-Teams, denn die Rolle wird zentral verwaltet.

---

## Danach: Terraform vom PC aus

**Wichtig:** Der State liegt aktuell in CloudShell (`~/swfw-cop-aws-2026/terraform.tfstate`). Wer welchen State führt, muss eindeutig sein:

- **Ist das Lab vollständig abgebaut** (`terraform state list` in CloudShell ergibt 0), startest du lokal frisch. Den CloudShell-State brauchst du dann nicht.
- **Existieren noch Ressourcen:** In CloudShell über **Actions → Download file** die Datei `swfw-cop-aws-2026/terraform.tfstate` herunterladen und lokal in den Projektordner legen. Danach **nur noch lokal** arbeiten.

**Auf dem PC (PowerShell im Projektordner):**
```powershell
cd C:\Users\stp\Documents\GitHub\swfw-cop-aws-2026
terraform init
terraform plan -out=tfplan
terraform apply -parallelism=20 tfplan
```
- `terraform.tfvars` bleibt unverändert, mit `aws_profile = "<aws-profile>"`.
- Der `local-exec` braucht `bash` und `openssl` im PATH. Mit Git Bash ist beides vorhanden. Den Windows-Fix gibt es seit Commit `c149f26`.
- **Laufen die Credentials während des `apply` ab**, bricht Terraform mit `ExpiredToken` ab. Dann Variante 2 wiederholen und erneut `plan` und `apply` ausführen. Terraform macht da weiter, wo es aufgehört hat.

---

## Aufräumen nach dem Lab

```powershell
aws configure set aws_access_key_id     "" --profile <aws-profile>
aws configure set aws_secret_access_key "" --profile <aws-profile>
aws configure set aws_session_token     "" --profile <aws-profile>
Remove-Item $HOME\saml.txt -ErrorAction SilentlyContinue
```
Oder den Abschnitt `[<aws-profile>]` in `%USERPROFILE%\.aws\credentials` von Hand löschen.

---

## Zur Frage: Lässt sich das Timeout der Web-Konsole bzw. von CloudShell hochsetzen?

**Nein, nicht per Befehl.**

| Timeout | Dauer | Einstellbar? |
|---|---|---|
| **CloudShell-Inaktivität** | ca. 20–30 min ohne Tastatureingabe | **Nein.** Fest von AWS vorgegeben, weder per CLI noch in den Einstellungen änderbar. Laufende Befehle zählen nicht als Aktivität. Auch `tmux`, `screen` und `nohup` helfen nicht, weil die Umgebung beendet wird. |
| **CloudShell-Sitzung insgesamt** | max. ca. 12 h | Nein |
| **Konsolen-Sitzung (SAML)** | Minimum aus der *Maximum session duration* der Rolle und dem `SessionDuration`-Attribut in Idira | Nur über das Cloud-Team bzw. den Idira-Admin: Rolle `sso_admin` in IAM und die Idira-App-Konfiguration |

**Was hilft:**
- Den CloudShell-Tab im Vordergrund lassen und etwa alle 10 Minuten eine Taste drücken.
- Plan B (dieses Dokument): Terraform lokal, Laufzeit bis zur maximalen Sitzungsdauer der Rolle.
- **Plan C, die robusteste Lösung:** eine kleine EC2-Instanz (z. B. t3.small, Amazon Linux) mit Instance Profile als „Terraform-Runner“. Verbindung über **SSM Session Manager**, `terraform apply` läuft in `tmux`. Das überlebt Verbindungsabbrüche und braucht weder ablaufende Credentials noch Inaktivitäts-Timeouts. Mit der Rolle `sso_admin` kannst du die Instanz und ihre Rolle selbst anlegen. Die Schritte stehen in [plan-c.md](plan-c.md).
