# swfw-cop-aws-2026 – Deployment Log: Attempts, Failures, Root Causes and Fixes

This is a chronological record of what was tried while deploying the lab (Cloud WAN, TGW, VM-Series managed by Strata Cloud Manager) into the corporate AWS account. For each step it covers why things failed and how they were fixed.
Account IDs, TSG IDs, public IPs, instance IDs and secrets are deliberately left out.

Related docs:
- [Cop-aws-install.md](Cop-aws-install.md): install guide (German)
- [plan-b.md](plan-b.md): use temporary session credentials locally (German)
- [plan-c.md](plan-c.md): EC2 Terraform runner with SSM and tmux (German), **the approach that works**
- [chat.md](chat.md): chat summary (German)
- [compare.md](compare.md): local vs. CloudShell vs. EC2 runner, pros and cons

---

## Current state (2026-12-29)

| Item | Status |
|---|---|
| Code | Fork `spatscheider/swfw-cop-aws-2026`, commit `c149f26` (default tags, permissions boundary, Windows local-exec fix) |
| Execution environment | **EC2 runner `tf-runner`** (t3.large, AL2023), reached via SSM Session Manager, Terraform runs inside `tmux`. Probably launched in **eu-central-1**, not eu-west-1 (see 8.2), so pass `--region eu-central-1` for runner commands |
| `name` | `stp-cop` (lowercase, ≤ 20 chars) |
| Regions | eu-west-1 / eu-west-2 / eu-west-3 |
| Quotas | VPC: eu-west-1 = 20, eu-west-2 = 10 · EIP: eu-west-1 = 15, eu-west-2 = 10 |
| SCM | Service account works. Parent folder `ngfw-shared/AWS` exists and is not managed by Terraform. |
| First (failed) deployment | Fully destroyed and verified clean (VPCs, EIPs, instances, NAT GWs, core network, IAM roles, DNS zones, key pairs, SCM folders) |
| Deployment | ✅ **Fully deployed** (1384 resources, then 108 more for the firewalls after the Marketplace fix). SCM folders and snippets under `ngfw-shared/AWS/stp-cop` created |
| Marketplace | ✅ VM-Series BYOL subscribed (2026-12-29 15:54 UTC) |
| SCM onboarding | ✅ (2026-12-30) All 6 firewalls connected, each in its correct folder. **Root cause:** the serial numbers were not associated with the SCM tenant. Fixed in SCM → *System Settings → Device Associations* (see 8.4) |
| Drift check | ✅ `terraform plan` → `No changes.` State backed up to S3 |
| Push Config | ✅ Test push to one firewall first (still connected, routes OK), then the remaining 5. All jobs OK, all 6 still connected |
| Functional tests | ✅ GWLB targets healthy (3/3) · DC route `10.9.0.0/16` propagated in Cloud WAN · prod11 → DC host and prod11 → prod21 (cross-region) ping OK · dev16 → internet `200` via NAT GW · prod → internet intentionally blocked (only segment `dev` has `send-to` security) |
| **Status** | 🎉 **Lab fully operational** (2026-12-30) |

---

## 1. Preparing the repository

### 1.1 Project review: what is missing for SSO and SCM?
- The repository is a clone of `rweglarz/swfw-cop-aws-2026`, so `origin` pointed to the upstream author.
- Gaps identified:
  - No `terraform.tfvars`
  - No SCM credentials
  - No way to set company-mandated AWS tags
  - No IAM permissions boundary support
  - A local-exec provisioner that breaks on Windows

### 1.2 Code changes (commit `c149f26`)

| Change | File | Reason |
|---|---|---|
| `default_tags` variable, applied to all 4 AWS providers | `variables.tf`, `main.tf` | Corporate accounts often require owner or cost-center tags |
| Optional `iam_permissions_boundary` on both IAM roles | `variables.tf`, `iam.tf` | SSO permission sets often allow role creation only with a boundary |
| `interpreter = ["bash", "-c"]` on the key-encryption local-exec | `cwan-web-alb.tf` | Terraform on Windows uses `cmd.exe` by default, where `chmod` does not exist |
| `terraform fmt` | `scm-conn.tf` | Cosmetic only |

### 1.3 Git: pushing to the wrong remote
- **Problem:** `origin` = `rweglarz/swfw-cop-aws-2026`. A push would have targeted the upstream author's repo and failed for lack of write access.
- **Fix:**
  ```bash
  git remote rename origin upstream
  git remote add origin https://github.com/spatscheider/swfw-cop-aws-2026.git
  git push -u origin main
  ```
- To pull upstream updates: `git fetch upstream && git merge upstream/main && git push`

---

## 2. SCM (Strata Cloud Manager)

| Step | Result |
|---|---|
| Service account with `client_id`, `client_secret` and `scope: tsg_id:<tsg>` in `scm_creds.json` (gitignored) | OAuth token OK, folder API readable |
| Parent folder | Default `ngfw-shared` exists. We wanted AWS next to Azure, so the folder `AWS` was created under `ngfw-shared` via the API and `scm_parent_folder = "AWS"` was set |
| `temp-import.tfx` | Contains folder UUIDs from the original author's tenant. **Do not use.** Inactive because of the `.tfx` extension. |

Folder layout Terraform creates:
```
All / ngfw-shared / AWS / <name> / <name>-<region>-gwlb | <name>-<region>-conn / (per-firewall folders)
```

**Not verified:** whether the service account has write access. A 403 on apply would mean it needs the Superuser or Network Admin role.

---

## 3. Licensing and bootstrap

- **6 VM-Series firewalls**, all m5.xlarge:
  - 2× GWLB in eu-west-1, 1× GWLB in eu-west-2
  - 2× Connectivity/VPN in eu-west-1, 1× Connectivity/VPN in eu-west-2
- The DC "firewall" is a Linux VM and needs no license.
- **vCPU licensing:** `plugin-op-commands … set-cores:2`, so the deployment profile needs **2 vCPUs per firewall** for 6 firewalls (plus 1–2 spare for rebuilds). If the profile uses 4 vCPUs, `set-cores` must be changed to match.
- **Device certificate:** CSP → Assets → Device Certificates → Generate Registration PIN. PIN ID and PIN value go into `bootstrap_options.common`. One PIN covers all firewalls.
- Warning `Value is base64 encoded` (from the VM-Series module): harmless, but the authcode and PIN are stored **in cleartext in the state**. Treat `terraform.tfstate` as a secret.

---

## 4. tfvars pitfalls

| Pitfall | Symptom / risk | Fix |
|---|---|---|
| Two IPs inside one `mgmt_ips` object: `{ cidr = "a/32","b/32", … }` | Invalid HCL | One object per IP |
| `name = "stp-swfw-cop-aws-2026"` (21 chars) | Target group `<name>-web-backend` = 33 chars, AWS allows 32 → apply would fail | `name` ≤ **20 chars** |
| `name = "stp-CoP"` (uppercase) | Route53 stores zone names in lowercase (`<name>.internal`), so Terraform may show a perpetual diff or replacement | Lowercase only: `stp-cop` |
| `~/.ssh/id_rsa.pub` did not exist (only `id_ed25519.pub`) | `file()` fails | Generated a dedicated RSA 4096 key `~/.ssh/aws-lab(.pub)` and set `ssh_key_file` |
| SSH key type | Not sure whether VM-Series accepts ed25519 logins | RSA 4096 recommended. With PuTTYgen, export the public key in **OpenSSH format** (`ssh-rsa AAAA…`); the private key goes to OpenSSH via Conversions → Export. File name is free to choose. |
| VS Code shows "Unexpected attribute" in `terraform.tfvars` | False positive from the Terraform language server | Ignore |

---

## 5. Attempt 1: Local deployment from the Windows PC with AWS SSO ❌

### 5.1 `aws configure sso` with the sign-in URL
```
SSO start URL: https://signin.aws.amazon.com/saml
→ InvalidRequestException: Invalid start url provided
```
- **Root cause:** The Idira login is a **SAML federation directly into an IAM role**, not IAM Identity Center. `aws configure sso` only works with an Identity Center portal URL (`https://<id>.awsapps.com/start`).
- Also wrong: the profile name was entered at "SSO registration scopes". That prompt should just get Enter (default `sso:account:access`).

### 5.2 `aws configure sso` with `awsapps.com/start`
- **Root cause:** The URL needs `https://` and the company-specific subdomain. In our case no Identity Center portal exists at all.

### 5.3 Local `terraform plan` without credentials
- With `aws_profile = null`: only `No valid credential sources found` (×4 providers). No syntax or type errors.
- Useful as a configuration smoke test, but a real plan needs AWS credentials.

**Conclusion:** Without Identity Center there is no CLI profile. Options were saml2aws (Browser provider), CloudShell, or an EC2 runner. → Switched to CloudShell.

---

## 6. Attempt 2: AWS CloudShell ❌ (partially deployed, then destroyed)

### 6.1 Setup (worked)
1. Log in to the console via Idira → CloudShell in eu-west-1.
2. Install Terraform 1.17.3 into `~/bin`.
3. `git clone` the fork.
4. Upload `terraform.tfvars`, `scm_creds.json` and `aws-lab.pub` via **Actions → Upload file**. Never upload the private key.
5. Delete the `aws_profile` line, because CloudShell uses the console session credentials.
6. `export TF_PLUGIN_CACHE_DIR=/tmp/tf-cache`, because the home directory is limited to 1 GB.

### 6.2 Stumbling blocks during setup

| Pitfall | Explanation / fix |
|---|---|
| `init` downloads modules from `rweglarz/...` instead of the fork | Expected: module `source` URLs are hard-coded. The VM-Series module is pinned to a **branch** (`fix-ec2-eip`), not a tag. Fork and pin it for long-lived use. |
| `terraform plan -out=tfplangit -C … -v` printed only the version | Two commands were pasted onto one line. Run each command separately. |
| `grep '^Plan:' plan.log` finds nothing | Terraform writes ANSI color codes before `Plan:`. Use `grep 'Plan:'` (or `-no-color`). |

First plan: `Plan: 1384 to add` → apply started (still with `name = "stp-CoP"`).

### 6.3 Failure: CloudShell inactivity timeout
- CloudShell ends the session after **~20–30 min without keyboard input**. A running command does **not** count as activity, and processes are killed.
- At that point **654 resources** had been created.
- **Not configurable:** there is no command or setting to raise the CloudShell idle timeout. The console session length is controlled by the role's *max session duration* and the IdP session attribute, both admin-managed.
- Re-applying the old plan → `Saved plan is stale`. After any interruption, run a **new** `plan`.
- After a CloudShell restart, `/tmp` is wiped, so the provider cache is gone → `Required plugins are not installed`. Fix: `terraform init` again. The cache export was added to `~/.bashrc`.

### 6.4 Failure: errors on the next apply

| Error | Root cause | Fix |
|---|---|---|
| `OptInRequired` on `RunInstances` | VM-Series BYOL is not subscribed in AWS Marketplace | Subscribe: `https://aws.amazon.com/marketplace/pp?sku=6njl1pau431dv1qxipg63mvah` → Continue to Subscribe → Accept Terms (free for BYOL, account-wide) |
| `VpcLimitExceeded`, `InternetGatewayLimitExceeded` | Default quota is **5 VPCs per region**. The lab needs 15 (region1), 7 (region2), 3 (region3). The IGW quota is tied to the VPC quota. | `service-quotas request-service-quota-increase`, code `L-F678F1CE`: eu-west-1 → 20, eu-west-2 → 10 |
| `already attached to Core Network` (8×) | Cloud WAN VPC attachments were **being created when CloudShell was killed**, so they exist in AWS but not in state | See 6.5 |

Elastic IP quota (`L-0263D0A3`, default 5) was also raised proactively. Calculated from the code:

| | eu-west-1 | eu-west-2 |
|---|---|---|
| NAT GWs (security VPC, 2 AZs) | 2 | 2 |
| GWLB firewalls (mgmt + public each) | 4 | 2 |
| Conn firewalls (mgmt + public each) | 4 | 2 |
| Jumphost | 1 | 1 |
| DC firewall | 1 | – |
| **Needed / requested** | **12 / 15** | **7 / 10** |

The quota requests were approved within minutes to about an hour. Approval status: `aws service-quotas list-requested-service-quota-change-history`.

### 6.5 Decision: destroy everything and start clean

**Attempt A: `terraform import` of the orphaned attachments ❌**
- An `imports.tf` with import blocks does not help, because `destroy` does not process import blocks.
- CLI `terraform import` → hundreds of `Invalid for_each argument` / `Invalid index` errors.
- **Root cause:** After the partial destroy many values (subnet and VPC IDs) are unknown. `terraform import` evaluates the full configuration, and `for_each` cannot use unknown values.

**Attempt B: delete the orphans directly with the AWS CLI ✅**
```bash
aws networkmanager delete-attachment --region us-west-2 --attachment-id <id>   # x8
# wait until list-attachments returns 0
terraform destroy -parallelism=20
```
→ `Destroy complete! Resources: 23 destroyed.` (including core network and global network; the core network alone took ~11 min)

Notes:
- The Network Manager / Cloud WAN API is always called in **us-west-2**.
- A VPC with an attachment cannot be deleted, and the core network cannot be deleted while attachments exist.
- Do not delete the core network manually while resources are still in state.

**Verification (all 0 / empty):** VPCs, EIPs, instances and NAT GWs in eu-west-1/2/3, core networks, IAM roles `stp-*`, Route53 zones, key pairs, Terraform state. On the SCM side: no `stp-*` folders or snippets left, the `AWS` folder kept.

### 6.6 Region check
Quota and availability across EU regions:
- eu-central-2, eu-south-1 and eu-south-2 are **blocked** (SCP / not enabled).
- All other regions have the default limit of 5 VPCs, so switching regions would not have avoided the quota increase. Region1 always needs 15 VPCs.
- → Stayed with eu-west-1/2/3 after the quota approvals.

**Conclusion:** CloudShell is fine for short tasks, but an apply of more than an hour with ~1400 resources does not survive the idle timeout.

---

## 7. Plan B (documented, not used): local Terraform with session credentials

Two ways to get temporary credentials into the AWS profile `<aws-profile>`, so `terraform.tfvars` stays unchanged:
1. **From CloudShell:** `aws configure export-credentials --format env-no-export` → copy into the local profile. Short-lived (often 15–60 min).
2. **From the browser:** capture the `SAMLResponse` of the Idira login (DevTools → Network → POST `signin.aws.amazon.com/saml`) → `aws sts assume-role-with-saml --duration-seconds …`. Lifetime up to the role's max session duration (1–12 h). The assertion is valid for only ~5 min.

Credentials were deliberately **not** put into `terraform.tfvars`: that would require provider code changes and would place admin credentials in a file that is easy to share. Details: [plan-b.md](plan-b.md).

---

## 8. Attempt 3: Plan C, EC2 runner with SSM and tmux ✅ (current)

### 8.1 Setup (run from CloudShell, each block takes seconds)
1. **IAM role `tf-runner`** (EC2 trust) with `AdministratorAccess` and `AmazonSSMManagedInstanceCore`, plus an instance profile.
2. **Network:** `aws ec2 create-default-vpc` in eu-west-1 (there was none). Security group `tf-runner` with **no inbound rules**.
3. **Instance:**
   - t3.large running Amazon Linux 2023
   - 30 GB gp3, encrypted
   - IMDSv2 required
   - Auto-assigned public IP (not an EIP)
   - User data installs git, tmux, unzip, openssl and Terraform 1.17.3, and sets `AWS_DEFAULT_REGION` and `TF_PLUGIN_CACHE_DIR` in `/etc/profile.d`
4. Wait until SSM reports `PingStatus = Online` (~2–3 min).
5. **File transfer via a private S3 bucket** (`tf-runner-<account>`, public access blocked): upload `terraform.tfvars`, `scm_creds.json` and `aws-lab.pub` from CloudShell, download on the runner, then **delete them from the bucket**.
6. On the runner:
   ```bash
   aws ssm start-session --target <instance-id>   # from CloudShell
   bash -l
   tmux new -s tf
   git clone https://github.com/spatscheider/swfw-cop-aws-2026.git
   # copy files from S3, delete the aws_profile line from tfvars
   aws sts get-caller-identity   # → assumed-role/tf-runner/<instance-id>
   terraform init
   terraform plan -out=tfplan    # → Plan: 1384 to add
   ```

### 8.2 Stumbling blocks during runner setup

| Pitfall | Explanation / fix |
|---|---|
| IAM block run twice → `EntityAlreadyExists`, `LimitExceeded: InstanceSessionsPerInstanceProfile: 1` | Harmless. The first run had already succeeded (a profile can hold only one role). Verify with `get-instance-profile` / `list-attached-role-policies`. Paste each block **once**. |
| `run-instances` may fail with "Invalid IAM Instance Profile" right after creation | IAM propagation delay. Wait ~10 s and retry. |
| SSM session starts in `sh` as `ssm-user` | Run `bash -l` first so the `/etc/profile.d` settings are loaded |
| Variables like `$SUBNET` and `$SG` are lost when CloudShell restarts | Re-derive them via `describe-*` queries. `IID` and `BUCKET` are persisted in `~/.bashrc`. |
| Verify you are inside tmux | `echo ${TMUX:-"NOT in tmux"}` |
| Runner ended up in **eu-central-1** instead of eu-west-1 (tmux status shows hostname `….eu-ce…`) | CloudShell sets `AWS_REGION` to the console region, and it **takes precedence** over `AWS_DEFAULT_REGION`. Harmless for the lab, since the provider regions are fixed in the code. But: pass `--region <runner-region>` for `ssm start-session` and `ec2 stop/start-instances`. On the runner (`AWS_DEFAULT_REGION=eu-west-1`) `describe-subnets … default-for-az` returns `None`, because there is no default VPC in eu-west-1. Next time: `export AWS_REGION=eu-west-1` in CloudShell before creating the runner. Verify with IMDSv2 `meta-data/placement/region`. |

### 8.4 Apply on the runner: results and issues

| Issue | Root cause | Fix |
|---|---|---|
| First apply: everything created except the 6 VM-Series → `OptInRequired` | The Marketplace subscription had still not been completed (also on the second apply at 15:52) | Subscribed in the console: product page → *View purchase options* → *Accept terms* → status **Active**, offer ID `6njl1pau431dv1qxipg63mvah`. Verified with `aws ec2 run-instances --dry-run --region eu-west-1 --image-id <PA-VM-AWS-12.1.9 AMI> …` → `DryRunOperation` |
| Re-plan after the failed apply | — | `Plan: 108 to add, 0 to change, 0 to destroy` → apply OK (~5 min) |
| Firewalls do not appear in SCM (even after ~17 h) | Initially suspected: the deployment profile lacked SCM management (fixed after bootstrap). The console log showed `Successfully installed license key using authcode …`, so licensing itself was fine. **Actual root cause:** the firewall serial numbers were **not associated with the SCM tenant**. | SCM → *System Settings → **Device Associations*** → add the 6 serials. Within minutes all firewalls were `connected=True`, and the bootstrap `dgname` placed each one into its Terraform-created folder automatically. **No license fetch, SSH or rebuild needed.** |
| SSH to a firewall mgmt IP times out | The mgmt security group only allows `mgmt_ips`. The current public IP was probably different (GlobalProtect not connected or another gateway). | Check with `curl ifconfig.me`. If needed, add the IP to `mgmt_ips` and run plan/apply (only SG rules and SCM addresses change). Not needed when managing via SCM. |
| Fear of a push breaking the firewalls (inherited "default" config) | Folders above `AWS` (`All`, `ngfw-shared`) could carry Home-Lab specific device settings (mgmt IP, DNS, service routes) | Checked via the API: only predefined snippets, interface-less zones and public DNS variables. Device settings are not readable with the service account (403), so they were checked in the UI. **Pushed one firewall first**, verified it stayed connected and its routes came up, then pushed the rest. |
| Hostnames changed to `PA-VM` / the serial after onboarding or push | The hostname is set locally by bootstrap, but the SCM config has none, so SCM overrides it | Cosmetic. Set the hostname per device in SCM (Device Setup → General Settings), or add it via Terraform later |
| `prod11` → internet: `000` | Not a bug: the Cloud WAN policy has `send-to security` only for segment `dev`, so prod has no default route | Test internet egress from a dev VM (`dev16` → `200`) |
| `terraform state show` → "No state file was found" in the SSM session | SSM starts `sh` in `$HOME`, not in the project directory | `bash -l`, `tmux attach -t tf \|\| tmux new -s tf`, `cd ~/swfw-cop-aws-2026` |
| Useful check without SSH | — | `aws ec2 get-console-output --region <r> --instance-id <fw> --latest --output text \| grep -iE 'licen\|bootstrap\|error'` shows bootstrap and license results |

### 8.3 Why this works
- The **instance profile credentials rotate automatically**, so there is no SSO or SAML expiry.
- **tmux** keeps `apply` running when the SSM session, CloudShell or the browser disconnects. Detach with `Ctrl+b d`, re-attach with `tmux attach -t tf`.
- No open inbound ports.
- Cost: ~0.09 USD/h running. Stopped, only EBS storage is billed.

---

## 9. Remaining steps

1. ~~Marketplace subscription~~ ✅ · ~~Apply~~ ✅
2. Back up state: `aws s3 cp terraform.tfstate s3://tf-runner-<account>/state/`
3. ~~SCM onboarding~~ ✅ (via Device Associations)
4. ~~Push Config and functional tests~~ ✅
5. Optional: set hostnames in SCM. Test the web demo: `curl --cacert certs/ca.crt https://<alb-dns>/` from a lab IP. Check the traffic logs in SCM (Log Viewer).
5. When idle, stop the runner: `aws ec2 stop-instances --instance-ids <id>`
6. Teardown later: `terraform destroy` on the runner, then remove the runner (instance, SG, instance profile, role, bucket) per [plan-c.md](plan-c.md) part 5.

---

## 10. Lessons learned (quick reference)

1. **Check account prerequisites before the first apply:** Marketplace subscription, and VPC / EIP / vCPU quotas per region. `terraform plan` validates none of these.
2. **SAML federation is not IAM Identity Center:** `aws configure sso` will not work, so plan the execution environment accordingly.
3. **Do not run long applies in CloudShell.** Use an EC2 runner with an instance profile and tmux.
4. **After an interrupted apply:** run a new plan (the old one is stale), and expect orphaned resources that are not in state.
5. **Orphans after a partial destroy:** `terraform import` may be impossible (unknown `for_each`), so delete the orphans via the CLI and re-run `destroy`.
6. **Naming:** lowercase, ≤ 20 chars. Fix it before the first apply. Renaming later recreates almost everything.
7. **State contains secrets** (bootstrap authcode and PIN). Never commit it, and keep backups private.
8. **Keep state in one place only** (CloudShell, PC or runner). Never work on two copies.
9. **Check the licensing before bootstrap:** the deployment profile must include SCM management **before** the firewalls boot.
11. **Firewalls not showing up in SCM? Check Device Associations first.** The serials must be associated with the SCM tenant (*System Settings → Device Associations*). Only if that does not help, look at the license (`request license fetch`) or rebuild.
10. **CloudShell `AWS_REGION` overrides `AWS_DEFAULT_REGION`:** set `AWS_REGION` explicitly when creating resources from CloudShell.
