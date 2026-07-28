# Mozie Codex Plugin

Mozie connects Codex to the public Mozie MCP server and adds focused campaign
skills for fast, accurate work in the user's authorized workspace.

## Included

- A remote MCP configuration for `https://mcp.mozie.app`.
- Five workflow skills:
  - launch a campaign and build a verified shortlist;
  - prepare creator identity, contacts, pricing, and outreach readiness;
  - draft, approve, send, verify, and triage campaign email;
  - manage deals, agreements, deliverables, and content review;
  - reconcile campaign outcomes and close safely.
- Public listing metadata, required Mozie branding assets, and public website,
  privacy-policy, and terms links.
- No server source code, credentials, tokens, customer records, or internal operational configuration.

The plugin is intentionally public self-serve. Outreach is email-only. It does
not expose managed operations, Instagram or WhatsApp automation, provider-event
controls, admin tools, or finance writes.

## Local testing

The repo marketplace is at `.agents/plugins/marketplace.json`. After validating
the package, install the local plugin from that marketplace and test it in a new
Codex thread with a low-privilege demo workspace.

## Public submission

Submit as a **With MCP** plugin through the OpenAI Platform using the production MCP URL. Do not submit an existing ChatGPT app ID and do not add a public source repository merely to distribute this plugin.

See [RELEASE-SECURITY.md](RELEASE-SECURITY.md) for the mandatory response, tenancy, and review controls.
Use [REVIEW-SUBMISSION.md](REVIEW-SUBMISSION.md) to enter the release notes and
required reviewer tests in the submission portal.
