# Where to run Terraform: local PC vs. AWS CloudShell vs. EC2 runner

A comparison of the three execution environments tried for deploying swfw-cop-aws-2026 into the corporate AWS account (Idira SAML federation, no IAM Identity Center).
See [steps.md](steps.md) for the full deployment history and [plan-c.md](plan-c.md) for the EC2 runner setup.

---

## Comparison

| Criterion | Local (Windows PC) | AWS CloudShell | EC2 runner (`tf-runner`) |
|---|---|---|---|
| **AWS access** | ❌ Difficult in our setup: Idira is SAML without Identity Center, so there is no CLI profile. Only possible via Plan B (capture the SAML assertion or export credentials) | ✅ Automatic via the console session | ✅ Via the instance profile, no login needed |
| **Credential expiry** | ❌ Expire after 1–12 h (exported CloudShell credentials often after 15–60 min) and must be renewed manually | ⚠️ Tied to the console session | ✅ Rotated automatically by AWS, never expire |
| **Long runs (apply > 1 h)** | ⚠️ Works if the PC stays awake and online (no sleep, no VPN drop) and the credentials do not expire | ❌ Idle timeout after 20–30 min, not configurable, running processes are killed | ✅ tmux keeps running even with the browser, CloudShell or laptop closed |
| **Setup effort** | ⚠️ Terraform and Git already installed, but every run needs fresh credentials | ✅ A few minutes (install Terraform, upload files) | ⚠️ One-time, ~15 min (IAM role, VPC, instance, S3 bucket) |
| **Cost** | ✅ None | ✅ Free | ⚠️ ~0.09 USD/h running, ~2.60 USD/month stopped (EBS only). Negligible next to the lab itself |
| **Performance** | ⚠️ Depends on laptop and connection. API calls go over the internet or VPN | ⚠️ Limited RAM and CPU, 1 GB home, `/tmp` lost on restart | ✅ 8 GB RAM, 30 GB disk, fast AWS-internal API paths. Can be resized |
| **State handling** | ✅ Local file under your control | ❌ Home is deleted after 120 days without use, and a reset wipes everything | ✅ On the EBS volume, plus backup to S3 |
| **OS quirks** | ⚠️ `local-exec` needs Git Bash and openssl (fixed in `c149f26`), `~` path handling | ✅ Linux, no issues | ✅ Linux, no issues |
| **Usability** | ✅ VS Code, direct file editing, copy & paste, normal Git workflow | ⚠️ Browser terminal, upload and download via menus, clumsy copy & paste | ⚠️ Terminal via SSM (browser or CloudShell), files via S3 or `git pull`, tmux knowledge needed |
| **Code changes** | ✅ Edit, test and commit in one place | ⚠️ Edit locally → push → `git pull` in CloudShell | ⚠️ Same as CloudShell: edit locally → push → `git pull` on the runner |
| **Security** | ⚠️ Admin credentials on the laptop (`~/.aws/credentials`), state with authcode and PIN also on the laptop | ✅ No credentials outside AWS, session bound to your user | ⚠️ Instance with an **admin role**. Mitigated by: no inbound ports, IMDSv2 required, SSM-only access, encrypted volume. Stop it when idle |
| **Audit trail (CloudTrail)** | ✅ Actions recorded as `sso_admin/<user>` | ✅ Actions recorded as `sso_admin/<user>` | ⚠️ Actions recorded as `tf-runner/<instance-id>`. Who was operating it is only visible in the SSM session logs |
| **Network / corporate proxy** | ⚠️ Possible issues with the corporate proxy or TLS inspection (GitHub, Terraform Registry, SCM API) | ✅ Direct internet access | ✅ Direct internet access |
| **Cleanup** | ✅ Nothing, except deleting the credentials | ✅ Nothing | ⚠️ Remove instance, security group, IAM role, instance profile and bucket manually ([plan-c.md](plan-c.md), part 5) |

---

## Which environment for which task?

| Task | Recommendation |
|---|---|
| Short tasks: `plan`, checks, `aws` queries, quota requests | **CloudShell** |
| Long `apply` / `destroy` (Cloud WAN, ~1400 resources) | **EC2 runner** |
| Developing and testing code, `terraform fmt` / `validate` | **Local** (no AWS access needed) |
| Deploying from the local PC | Only if Identity Center becomes available, or the role allows long sessions and Plan B works reliably |

---

## Recommendation for this lab: combine all three

1. **Local (VS Code):** edit code and docs, run `terraform fmt` and `validate`, `git push` to the fork.
2. **CloudShell:** only as a jump point, for `aws ssm start-session` to the runner and short queries.
3. **EC2 runner:** all `plan`, `apply` and `destroy` runs. The state lives there and is backed up to S3. Stop the runner when the lab is not in use.

Each environment then covers a weakness of the others:

| Environment | Weakness avoided |
|---|---|
| Local | No AWS access |
| CloudShell | Idle timeout |
| EC2 runner | Clumsy code workflow |
