# Sentinel automated incident response

> **Status: 80% complete, pending screenshots.**
> The playbooks, automation rule, test procedure, runbook, guides and write up are done. I have not run the lab yet. Results are marked "Pending lab run" or written as what I expect to see. Screenshots are marked "Screenshot pending". I will add them after the test and redact them first.

This is my SOAR practice project on Microsoft Sentinel. The playbooks enrich a new incident, assign it and post a Teams card. A phishing account takeover runbook sits beside them. I deploy this on the workspace from [SentinelHomeSOCLab](https://github.com/Sasa021/SentinelHomeSOCLab), then I add the evidence.

Nothing in this repository is a finding from a live run. Scores, incident numbers, screenshots and lessons stay marked as pending until I fill them from my own tenant. I will not invent numbers.

## What this shows

When the evidence is in, this project shows that I can wire a small response loop:

* An automation rule starts a Logic App that checks an IP with a free threat intelligence API and writes a comment on the incident.
* A second playbook assigns the incident and sets the severity.
* A third playbook posts an adaptive card to a Teams channel I control.

It also shows that I can walk a phishing account takeover using the NIST SP 800-61 phases, including revoke sessions, password reset and block sign in. I know that a personal information breach in South Africa may have to be reported to the Information Regulator under POPIA.

The proof will be my deployment, my screenshots and my report from the lab I ran.

## What is still pending

* The lab run, from [docs/lab-guide.md](docs/lab-guide.md) and [docs/testing.md](docs/testing.md).
* The 17 screenshots in [docs/screenshot-checklist.md](docs/screenshot-checklist.md).
* The real results and lessons in the sections below.
* The report from [docs/report-template.md](docs/report-template.md), copied to `docs/report.md`.

## Skills and tools

* Microsoft Sentinel automation rules and incidents
* Azure Logic Apps, Consumption plan, deployed from ARM templates
* Managed identity and Azure RBAC, including Microsoft Sentinel Responder
* Azure Key Vault for the API key
* AbuseIPDB free API, with the VirusTotal free public API as an optional swap
* Microsoft Teams adaptive cards
* KQL for Entra sign in and audit logs
* NIST SP 800-61 incident handling
* POPIA section 22 awareness for South Africa
* Safe test design so a lab rule cannot fan out across every incident

Azure, Logic Apps, Key Vault and Log Analytics can cost money. The AbuseIPDB free plan and a Microsoft 365 Developer Program sandbox (if I am eligible) cover the API and Teams without buying a licence. I read the cost section in [docs/lab-guide.md](docs/lab-guide.md) before I deploy. I delete the lab resources when I finish.

## MITRE ATT&CK techniques covered

These are the adversary techniques the runbook and the test incident are built around. They are not detections this repo claims to have produced.

| ID | Name | Where it is covered |
| --- | --- | --- |
| T1566 | Phishing | Runbook scenario and triage |
| T1566.002 | Spearphishing Link | Triage question on links |
| T1078 | Valid Accounts | Account takeover handling |
| T1078.004 | Cloud Accounts | Entra test user and sign-in queries |
| T1621 | Multi-Factor Authentication Request Generation | Sign-in triage |
| T1098 | Account Manipulation | Audit queries, eradication checks |
| T1114.003 | Email Forwarding Rule | Mailbox hunt when `OfficeActivity` exists |
| T1528 | Steal Application Access Token | OAuth consent review |
| T1550.004 | Web Session Cookie | Revoke sessions in containment |

The test analytics rule is tagged Initial Access and T1566 so the lab incident has a tactic. The query is a `print` statement. It does not detect live phishing mail.

## Architecture

```mermaid
flowchart TD
  analyticsRule[Lab analytics rule]
  incident[Sentinel incident]
  automationRule[Automation rule]
  enrich[IP enrichment playbook]
  assign[Assign and severity playbook]
  notify[Teams card playbook]
  vault[Key Vault]
  abuseipdb[AbuseIPDB free API]
  channel[Teams lab channel]

  analyticsRule --> incident
  incident --> automationRule
  automationRule --> enrich
  automationRule --> assign
  automationRule --> notify
  enrich --> vault
  enrich --> abuseipdb
  enrich --> incident
  assign --> incident
  notify --> channel
```

The automation rule calls the playbooks in that order and does not wait for a run to finish. The incident remains the place to confirm the comment, the owner, and the severity. Identities: each Logic App has a system assigned managed identity. Enrichment and assign use Microsoft Sentinel Responder. The Teams playbook uses Microsoft Sentinel Reader. Enrichment also has Key Vault Secrets User on the vault. Sentinel itself runs the playbooks as the Azure Security Insights principal with Microsoft Sentinel Automation Contributor on the resource group.

## Repo structure

```
.
├── README.md
├── LICENSE
├── automation-rules/
│   ├── README.md
│   └── lab-incident-creation.json
├── docs/
│   ├── lab-guide.md
│   ├── report-template.md
│   ├── screenshot-checklist.md
│   └── testing.md
├── evidence/
│   └── README.md
├── playbooks/
│   ├── README.md
│   ├── assign-and-set-severity/
│   ├── ip-enrichment/
│   └── teams-adaptive-card/
└── runbooks/
    └── phishing-account-takeover.md
```

`evidence/` has no screenshots yet. I add them with the names in the checklist, after redaction.

## How to reproduce

1. I use the existing Sentinel workspace from SentinelHomeSOCLab. I do not create a second workspace.
2. Follow [docs/lab-guide.md](docs/lab-guide.md). Plan on about 5 to 6 hours, plus wait time for the first scheduled run.
3. Trigger one synthetic incident with [docs/testing.md](docs/testing.md), then disable the analytics rule and the automation rule.
4. Optionally walk [runbooks/phishing-account-takeover.md](runbooks/phishing-account-takeover.md) against `lab-phish-test` only.
5. Save redacted screenshots under `evidence/` using [docs/screenshot-checklist.md](docs/screenshot-checklist.md).
6. Copy [docs/report-template.md](docs/report-template.md) to `docs/report.md` and fill it from the portal.

Lab only. My subscription, my tenant, no organisation data. Never commit API keys. The enrichment playbook reads the key from Key Vault. The Teams connection is an interactive sign-in stored by Azure.

## Results

Status: Pending lab run.

The "What I expect" column is my plan, not an observed result. I fill "My result" only from the portal and the Logic App runs.

| Item | What I expect | My result |
| --- | --- | --- |
| Date of the test (UTC) | One sitting, with the analytics rule enabled only until the first incident appears | Pending lab run |
| Incident number | One new incident from the test rule `LAB-SOAR-Test-Incident` | Pending lab run |
| Enrichment comment | A comment for `203.0.113.50`, the documentation address. It may show a score, empty fields or an error line, so I write down exactly what it says | Pending lab run |
| Owner and severity after the assign playbook | Owner is my lab analyst, severity High and status Active, which are the template defaults | Pending lab run |
| Teams card arrived | Yes, in the lab channel. The severity on the card may be the value from before the assign playbook ran | Pending lab run |
| Logic App run status for each playbook | Succeeded for all three. A failure here is still a result and I will write it down | Pending lab run |

Screenshot pending: the test incident overview with number, title and severity (evidence/11-test-incident.png).

Screenshot pending: the enrichment comment written by `pb-lab-ip-enrichment` (evidence/12-enrichment-comment.png).

Screenshot pending: the adaptive card in the lab Teams channel (evidence/14-teams-card.png).

Screenshot pending: run history for the three playbooks (evidence/15-logic-app-runs.png).

## Lessons learned

### From planning and building

These come from how I designed the project. They are not results from a run.

* **Scope the automation rule tightly.** The rule only matches incidents whose title contains `LAB-SOAR-Test-Incident`. That stops it from running on every incident.
* **Give each playbook the least access it needs.** Enrichment and assign use Microsoft Sentinel Responder. The Teams playbook only reads, so it uses Reader.
* **Keep keys out of git.** The AbuseIPDB key lives in Key Vault and the playbook reads it at run time.
* **Turn the test off.** I disable the analytics rule and the automation rule right after the first incident.
* **A green run is not a detection.** The test query is a `print` statement. It proves the playbooks start. It does not prove I can catch phishing.

### What I expect to learn from the run

Pending lab run. After the test I will write these in my own words:

* What I would change in the automation rule scope.
* What I would change in the playbooks.
* What I would keep as a manual step.
* What is still unfinished.

## About me

Mosa Mofokeng, Cyber Security Analyst in Cape Town. I hold the ISC2 Certified in Cybersecurity (CC) certification and a NEMISA Certificate of Completion for the Microsoft SC-200 Security Operations Analyst Associate course, and I am constantly in pursuit of skills, knowledge, and opportunities.

* LinkedIn: [linkedin.com/in/mosa-m-159919264](https://www.linkedin.com/in/mosa-m-159919264)
* GitHub: [github.com/Sasa021](https://github.com/Sasa021)

Licence: [MIT](LICENSE).
