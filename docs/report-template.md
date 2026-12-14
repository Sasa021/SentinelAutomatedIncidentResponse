# Lab report: Sentinel SOAR

Status: Pending lab run. I copy this file to `docs/report.md` and fill `docs/report.md`. I leave this template as it is so the prompts stay in git.

Author: Mosa Mofokeng

Date of the test (UTC): Pending lab run (write the date I ran the test)

Workspace name: Pending lab run (name only, no subscription id)

## 1. Purpose

Pending lab run. In my own words, what I built and what I wanted to show.

## 2. Environment

Answer from my tenant. Do not paste identifiers I do not want to publish.

- Sentinel workspace came from the SentinelHomeSOCLab repo: Pending lab run (yes or no)
- Resource group location: Pending lab run
- Logic Apps deployed: Pending lab run (list the three names)
- Key Vault created for this lab: Pending lab run (yes or no, name only)
- Teams channel used: Pending lab run (channel name only)
- AbuseIPDB plan shown on the account page: Pending lab run (for example free, and the daily limit the site displayed)
- Data tables that already existed (`SigninLogs`, `AuditLogs`, `OfficeActivity`, others): Pending lab run

## 3. What I deployed

Pending lab run. List the playbooks, the automation rule, and the analytics rule. Note anything I changed from the templates, such as severity or a VirusTotal swap.

## 4. How I tested

Follow [testing.md](testing.md). Then write what I did, including the time I enabled the analytics rule and the time I disabled it.

- Analytics rule disabled after the first incident: Pending lab run (yes or no)
- Automation rule disabled after the test: Pending lab run (yes or no)
- IP used in the query: Pending lab run (expect `203.0.113.50` unless I document a different lab IP and redact it in screenshots)

## 5. Results

Write only what the portal and the Logic App runs showed. If a step failed, say it failed and paste the error text after I remove secrets, tenant ids, emails, and IPs.

- Incident number: Pending lab run
- Incident title: Pending lab run
- Created time (UTC): Pending lab run
- Severity on the new incident: Pending lab run
- Severity after the assign playbook: Pending lab run
- Status after the assign playbook: Pending lab run
- Owner after the assign playbook: Pending lab run (describe it without a raw email if the report is public)
- Enrichment comment summary: Pending lab run (score and report counts from the comment, or the failure line)
- Teams card: Pending lab run (arrived or did not arrive)
- `pb-lab-ip-enrichment` run: Pending lab run
- `pb-lab-assign-severity` run: Pending lab run
- `pb-lab-teams-card` run: Pending lab run
- Did Sentinel start the Teams playbook before the other runs finished: Pending lab run (yes, no, or not sure)

## 6. Containment drill

Optional. Only for `lab-phish-test`. If I did not do it, write "not done".

- Revoke sessions: Pending lab run
- Password reset, without the password: Pending lab run
- Block sign-in: Pending lab run
- Second revoke after the password reset: Pending lab run
- Sign-in I observed afterwards, with the IP redacted: Pending lab run
- Account re-enabled: Pending lab run

## 7. Lessons learned

- What I would change in the automation rule: Pending lab run
- What I would change in the playbooks: Pending lab run
- What I would not automate: Pending lab run
- What broke, and how I noticed: Pending lab run
- What I still want to practise: Pending lab run

## 8. Personal information

Did this lab process personal information of anyone other than me? Pending lab run (Expected answer if I followed the guide: No.)

POPIA reminder: in a real incident, personal information of people in South Africa can trigger a duty to notify the Information Regulator and the data subjects under section 22 of the Protection of Personal Information Act 4 of 2013. This report is not a notification, and this lab is not that incident. See the runbook for the note I would escalate in a job.

## 9. Evidence index

| Checklist file | Added | Notes |
| --- | --- | --- |
| `evidence/01-workspace-sentinel.png` | Screenshot pending | Pending lab run |
| `evidence/02-key-vault-secret-name.png` | Screenshot pending | Pending lab run |
| `evidence/03-ip-enrichment-designer.png` | Screenshot pending | Pending lab run |
| `evidence/04-assign-designer.png` | Screenshot pending | Pending lab run |
| `evidence/05-teams-designer.png` | Screenshot pending | Pending lab run |
| `evidence/06-responder-role.png` | Screenshot pending | Pending lab run |
| `evidence/07-key-vault-role.png` | Screenshot pending | Pending lab run |
| `evidence/08-automation-rule.png` | Screenshot pending | Pending lab run |
| `evidence/09-playbook-permission.png` | Screenshot pending | Pending lab run |
| `evidence/10-analytics-rule-disabled.png` | Screenshot pending | Pending lab run |
| `evidence/11-test-incident.png` | Screenshot pending | Pending lab run |
| `evidence/12-enrichment-comment.png` | Screenshot pending | Pending lab run |
| `evidence/13-owner-and-severity.png` | Screenshot pending | Pending lab run |
| `evidence/14-teams-card.png` | Screenshot pending | Pending lab run |
| `evidence/15-logic-app-runs.png` | Screenshot pending | Pending lab run |
| `evidence/16-containment-test-user.png` | Screenshot pending | Optional, only if I did the containment drill. Pending lab run |
| `evidence/17-rules-disabled.png` | Screenshot pending | Pending lab run |

## 10. Cleanup

- Analytics rule disabled or deleted: Pending lab run
- Automation rule disabled or deleted: Pending lab run
- Logic Apps deleted or kept, and why: Pending lab run
- API connections deleted or kept: Pending lab run
- Key Vault deleted, soft deleted, or kept: Pending lab run
- AbuseIPDB key revoked or kept: Pending lab run
- Test user re-enabled, left blocked, or deleted: Pending lab run
- Budget or Cost Management checked on this date: Pending lab run
