# Evidence

This folder is where I add proof from my own lab. It is empty on purpose. Nothing in the templates or the guides is a result from a real run.

Screenshot pending: every file named in [docs/screenshot-checklist.md](../docs/screenshot-checklist.md). My write up notes go in `docs/report.md`. A short caption next to a screenshot is fine.

## Redact before I commit

I check every screenshot and every text file before `git add`. I remove or cover:

- IP addresses
- Tenant IDs
- Email addresses
- Secrets

Secrets include API keys, passwords, tokens, client secrets, connection strings, Shared Access Signatures and webhook URLs.

I also cover these if they are visible:

- Subscription IDs
- User object IDs
- The full incident URL when it contains a tenant id
- The browser address bar

I do not commit a picture of a Key Vault secret value, an AbuseIPDB or VirusTotal page that shows the key, or a Logic App run with the HTTP `Key` or `x-apikey` header visible. The enrichment playbook hides that header in the run history. If a run still shows it, I leave that step collapsed and I do not screenshot it.

If a screenshot shows personal information of anyone other than me, I do not commit it. This lab uses my own tenant and my own test user only.

A documentation address such as `203.0.113.50` is still an IP address. I crop it if I am unsure. I leave it only when my report says it is the RFC 5737 address from the test procedure.
