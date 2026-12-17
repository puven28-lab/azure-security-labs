# Lab NN: <Short title that names the outcome>

> **Scenario:** <Business problem in two lines. Who needs what, and what must be protected.>
> Example: "A small company needs a web server reachable from the internet, but admin access (SSH) must never be exposed to it."

| | |
|---|---|
| **Role lens** | Azure Administrator · Cloud Security |
| **AZ-900 / SC-900 / AZ-500 area** | <e.g. Networking, Identity> |
| **Skills shown** | <3 to 5 keywords, e.g. NSG, segmentation, least privilege> |
| **Time** | <e.g. 40 min> |
| **Cost** | <e.g. $0.00> |
| **Date** | YYYY-MM-DD |

---

## 1. Architecture

![Architecture diagram](diagram/architecture.png)

<One or two sentences on how traffic flows and where the security boundaries are.>
Diagram source: [`diagram/architecture.drawio`](diagram/architecture.drawio)

## 2. What I built

| Resource | Name | Purpose | Key settings |
|---|---|---|---|
| Resource group | `rg-labNN-<topic>` | Holds everything for this lab | Region: <region>, tags: project, owner |
| <Resource> | `<name>` | <why it exists> | <the settings that matter> |

## 3. Security decisions

The most important section. Each row is a choice I made, why, and what it protects against.

| # | Decision | Why | Risk reduced |
|---|---|---|---|
| 1 | <e.g. No public IP on the VM> | <Admins connect through Bastion instead> | <Removes the VM from internet scanning and brute-force attacks> |
| 2 | | | |
| 3 | | | |

<Optional: one line on a trade-off I accepted, e.g. "Bastion Developer allows one session at a time; fine for a lab, not for a team.">

## 4. Admin and operations

- **Naming:** <convention used, e.g. `type-workload-env`>
- **Tags:** <e.g. `project=az-security-labs`, `owner=<me>`>
- **Access (RBAC):** <who has which role, at which scope>
- **Cost control:** <budget, size chosen, why>
- **Monitoring:** <what I would watch in production, e.g. NSG flow logs, Defender for Cloud recommendations, activity log alerts>

## 5. Validation

Proof that the controls work. Every check has an expected and an actual result.

| Test | Expected | Result | Evidence |
|---|---|---|---|
| <e.g. Open blob URL without SAS> | <Denied> | <Denied ✅> | [screenshot](screenshots/01-denied.png) |
| <e.g. Open blob URL with read-only SAS> | <Allowed> | <Allowed ✅> | [screenshot](screenshots/02-allowed.png) |

> All screenshots are redacted: no subscription IDs, tenant IDs, emails, IP addresses, keys or SAS tokens.

## 6. Cleanup and cost

- **Deleted:** `rg-labNN-<topic>` on YYYY-MM-DD, confirmed empty in **All resources**
- **Cost:** $<amount> (checked in Cost analysis the next day)

## 7. Lessons learned

- **What went wrong:** <error or surprise>
- **Cause:** <what I found>
- **Fix:** <what I changed>
- **What I'd do in production:** <one line>

## 8. Next step

<One line: what I'll build next and how it extends this lab.>

---

<details>
<summary>Build steps (for anyone who wants to repeat this lab)</summary>

1. <Step>
2. <Step>

From Phase 2 onward, the build is in [`code/`](code/) (Azure CLI, Bicep or Terraform).

</details>
