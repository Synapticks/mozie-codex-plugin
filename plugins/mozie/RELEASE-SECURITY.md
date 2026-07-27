# Public release security contract

## Distribution boundary

The plugin package contains only the manifest, remote MCP URL, and public metadata. It must never contain server source, private documents, `.env` files, tokens, OAuth client secrets, API keys, test credentials, or customer data. The public manifest intentionally omits a source-repository link.

## Authentication and tenancy

- Require per-user OAuth at the remote MCP server.
- Resolve the active workspace and team from the authenticated session.
- Treat client-supplied workspace, team, and resource IDs as untrusted; verify membership and parent-resource ownership on every request.
- Permit context switching only among workspaces and teams returned for the authenticated user.
- Keep internal, administrative, and operations-only MCP servers out of this plugin.

## Tool safety and output minimization

The public server must inventory its `tools/list` result before submission and classify every tool. Read-only discovery, campaign, and reporting tools use `readOnlyHint: true`. State-changing tools use `readOnlyHint: false`. Any external send uses `openWorldHint: true`, `destructiveHint: true`, idempotency, and an explicit approval step.

Never return or log:

- signing tokens, invitation tokens or URLs, raw OAuth material, API-key IDs, provider connection IDs, credential hashes, or debug payloads;
- unrequested creator phone numbers or email addresses;
- customer records, message bodies, attachments, finance details, or raw identifiers outside the authenticated workspace and requested workflow.

Return only task-relevant fields. For contact enrichment, expose status or masked values by default. For contracts, return recipient status and a safe opaque identifier; a signing token must remain server-side. For outreach, create approval-gated drafts and return workflow status rather than claiming delivery before approval.

## Known customer-facing tool groups

| Group | Existing methods | Behavior | Response category |
| --- | --- | --- | --- |
| Context | `mcpContext.current`, `listWorkspaces`, `switch` | Read or switch authorized context | Workspace/team metadata only |
| Discovery | `creators.search`, `briefSearch`, `getMediaKit`, `discoverySearches.create`, `listResultSummaries`, ICP scoring | Read or start analysis | Creator profile, fit, audience, and metrics |
| Campaigns | Campaign health, creator transitions, rate cards, pricing refresh, collection approval | Read or update campaign state | Campaign status, pricing, and creator progress |
| Outreach | Threads, templates, drafts, `startOutreach`, `sendMessage`, `bulkEmail` | Read, draft, or send | Requested thread data and workflow status |
| Contracts and finance | Contract recipients, contact enrichment, payment obligations | Sensitive workspace work | Redacted recipient/contact state and financial summaries |

## Submission tests

Provide exactly five positive tests: OAuth context, brief-to-shortlist discovery, creator-media-kit retrieval, idempotent campaign update, and approval-gated outreach. Provide three negative tests: cross-workspace access denial, unconfirmed external-send denial, and a response-redaction regression test covering tokens, contacts, identifiers, and debug fields.

Use only synthetic fixtures and a no-MFA, low-privilege reviewer account. Do not place reviewer credentials in this repository.
