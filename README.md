# expense-tracker-infra — the AWS infrastructure, written as code

This repo holds the Terraform that defines everything my [expense-tracker app](https://github.com/hadyatotakhail08-web/expense-tracker) needs on AWS. Instead of creating a server by clicking around the AWS console (and forgetting what I clicked), the whole setup lives in files: versioned, reviewable, and — as a disaster-recovery drill proved — **rebuildable from scratch in about 17 seconds**.

**For non-engineers:** "infrastructure as code" means describing servers, firewalls and permissions in text files, and letting a tool (Terraform) create and update them from those files. If a file says "one server, SSH open to my IP only, HTTPS open to the world", that's exactly what gets built, every time — no console archaeology.

## What these files create

| What | Details |
| --- | --- |
| One EC2 server | Ubuntu 24.04 (t3.small), image ID looked up with `describe-images` (not copied from a tutorial) |
| Security groups ("firewall rules") | SSH open only to my IP; HTTPS open; HTTP only to redirect to HTTPS |
| IAM permissions | the server can read exactly one AWS Secrets Manager secret, and nothing else |
| AWS budget | $10/month, emails me at 80% — I pay for this myself, so cost is a feature, not homework |
| Tags on every resource | so "what is this and what does it cost?" has an answer later |
| Dev and prod | same code, different values (`environments/dev.tfvars`, `environments/prod.tfvars`) |

## State, and why you'll never find it in this repo

Terraform remembers what it created in a "state file". Mine lives in an S3 bucket with locking on (`use_lockfile = true`), so two runs can't change the same infrastructure at once. It never goes in git, because state files can contain secrets in plain text — the `.gitignore` in this repo blocks `*.tfstate` on principle.

## Drift detection — I broke it on purpose to prove it works

"Drift" is when reality stops matching the code (something changed outside Terraform). I tested this deliberately:

1. Stopped and started the instance from the console, so AWS gave it a new public IP — reality now disagreed with the code.
2. `terraform plan` reported exactly which values had drifted and how.
3. `terraform apply` put everything back to what the files describe.

That's the whole point of infrastructure as code: **the files win, not the console.**

## A plan I read wrong: in-place, not replace

When the platform needed more memory for Kubernetes, I changed the instance type in Terraform and braced for the plan to say "destroy and replace the server". It said `~ update in-place` instead: the AWS provider stops the instance, modifies it, and starts it again — the disk and its contents survive; only the public IP changes.

I now know to read a plan for what it actually says, not what I predicted it would say. (Practical consequence: changing instance type = a DNS repoint, not a rebuild-from-scratch.)

## The disaster-recovery drill — this repo's biggest test

The full platform story is in the [main repo](https://github.com/hadyatotakhail08-web/expense-tracker), but the infrastructure part of it belongs here:

1. `terraform destroy` — the entire AWS stack: instance, security groups, key pair, IAM role and policy, budget. Gone.
2. `terraform apply` — the whole stack rebuilt from these files, with a new public IP, **in ~17 seconds**.
3. Mid-drill, my internet connection dropped during the destroy. Terraform couldn't reach AWS or S3 and crashed, leaving an `errored.tfstate` and an orphaned state lock behind. Recovery: `terraform state push errored.tfstate` and `terraform force-unlock` by lock ID — Terraform's built-in crash-recovery flow, which I'd only ever read about until I needed it for real.

Total time from destroy-complete to a fully recovered production app (including DNS, Kubernetes, GitOps and TLS): **~23 minutes**, with git and these files doing the building.

If these files couldn't rebuild the platform, the drill would have failed. It didn't.

## Mistakes I made here (kept on purpose — they taught me the most)

- A placeholder bucket name (`YOUR-BUCKET-NAME`) survived into `main.tf` and broke `terraform init`. Habit formed: read every file back before planning, not just the one I was editing.
- A budget block appended from the terminal landed twice and broke the file. Habit formed: edit config in an editor, not with shell appends.
- Typed `yes` at an interactive variable prompt instead of reading what it was asking for — my IP became the invalid CIDR `yes/32`. Habit formed: use `-var-file` for inputs, and read every prompt before answering.
- Before making this repo public I ran the classic secret check — `git log -p | grep -iE "password|AKIA|BEGIN"` — to be certain no key or password ever entered this repo's history. Only safe references (ARNs) were found. I checked, rather than assumed.

## Using it

```
terraform init
terraform plan -var-file=environments/dev.tfvars
terraform apply -var-file=environments/dev.tfvars
```

## The other repos in this platform

- [expense-tracker](https://github.com/hadyatotakhail08-web/expense-tracker) — the app, CI/CD and monitoring
- [expense-tracker-ansible](https://github.com/hadyatotakhail08-web/expense-tracker-ansible) — the Ansible server automation
