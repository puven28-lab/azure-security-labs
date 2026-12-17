# Azure Security Labs

Hands-on labs built in my own Azure subscription. Each lab starts from a business problem, records the security decisions I made and why, and proves the controls work. Every lab is deleted after use, and costs are tracked.

## Labs

| # | Lab | Scenario | Skills shown | Status |
|---|---|---|---|---|
| 00 | [Cost guardrails](labs/lab-00-cost-guardrails/) | Stop a test subscription from producing surprise bills | Budgets, alerts, Cost analysis | ⬜ |
| 01 | [Resource organisation](labs/lab-01-resource-group/) | Keep a team's resources findable and safe from accidental deletion | Resource groups, tags, locks | ⬜ |
| 02 | [Network segmentation](labs/lab-02-vnet-subnets/) | Separate a web tier from a data tier | VNets, subnets, address planning | ⬜ |
| 03 | [Traffic filtering](labs/lab-03-nsg/) | Allow web traffic, block admin ports from the internet | NSGs, rule priority, least privilege | ⬜ |
| 04 | [Secure VM access](labs/lab-04-vm-bastion/) | Let admins manage a server that has no internet exposure | VMs, Bastion, SSH keys, no public IP | ⬜ |
| 05 | [Private storage](labs/lab-05-storage-access/) | Share a file with a partner for one hour only | Storage firewall, private containers, SAS, encryption | ⬜ |
| 06 | [Least-privilege access](labs/lab-06-rbac/) | Give an auditor view-only access | Entra ID, RBAC, scope | ⬜ |

Status: ⬜ planned · 🟨 in progress · ✅ done

## How each lab is documented

Every lab follows [LAB_TEMPLATE.md](LAB_TEMPLATE.md): scenario, architecture diagram, what I built, security decisions, admin and operations, validation, cleanup and cost, lessons learned.

## Repo rules I follow

- No secrets, keys, subscription IDs, tenant IDs, emails or IP addresses, ever. Screenshots are redacted.
- `.gitignore` blocks key files, Terraform state and `.env` files.
- Commits are made while I work, not in one push at the end.
- From Phase 2, every lab includes its infrastructure code (Azure CLI, Bicep or Terraform).

## About me
https://www.linkedin.com/in/puveneswaran-t/
