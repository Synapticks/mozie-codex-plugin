---
name: mozie-prepare-creators
description: Verify a Mozie campaign roster before outreach by resolving creator identity, duplicates, names, contact information, pricing, prior contact, and readiness. Use for roster cleanup, contact enrichment, personalization readiness, or pre-outreach review.
---

# Prepare Mozie creators

Produce a trustworthy, actionable roster. Do not send outreach.

## Guardrails

- Use only public Mozie `execute` in the active workspace and team. Use `search_docs` only when the current SDK shape is unclear.
- Never use managed-operations, admin, cross-tenant history, Instagram, WhatsApp, provider-event, or finance-write methods.
- Start with `mcpContext.current`; reject resources outside its workspace and team. Use stable idempotency keys for enrichment or other writes and verify every write with a fresh portal-facing read.
- Prefer one `execute` call for paginated reads and bounded workflow polling.

## Workflow

1. Identify one campaign; list likely matches and ask one consolidated question only if the target is ambiguous. Read its creator rows, existing threads, and authorized current-workspace campaign history page-by-page so pagination metadata is preserved.
2. Resolve identity using stable platform identifiers. Treat handles as aliases, not durable identity.
3. Detect duplicate rows before enrichment or drafting. Classify uncertain matches for review; never merge, remove, or contact them automatically.
4. Resolve personalization names with this precedence: verified greeting name, workspace display name, verified profile name. Never derive a first name from a handle or brand-like display name. If no trustworthy human name exists, use the campaign-approved neutral greeting such as `there` and report a warning; do not block email unless the campaign explicitly requires a human name.
5. Resolve contacts with this precedence: verified manual/operator value, then fetched or enriched value. Preserve source and verification state. Never overwrite a valid manual contact with enrichment or treat enrichment failure as proof that no contact exists.
6. Enrich only missing information. Poll returned workflows to a terminal state, then re-read the creator rows and the contact value rendered by the campaign.
7. Check authorized prior outreach, opt-outs, existing campaign membership, live threads, proposals, contracts, deals, and available pricing. Read each relevant email timeline before declaring no prior contact. If `withheldMessageCount` is nonzero, history is partial: do not infer that the creator was never contacted or never replied.
8. Apply channel-specific readiness: email requires a valid email and active email sender, never a phone, Instagram identity, or WhatsApp state.
9. Treat public draft exclusions and blockers as authoritative. Classify every row as one of: `ready`, `name_fallback`, `prior_contact`, `partial_history`, `missing_email`, `invalid_email`, `duplicate`, `opt_out`, `open_deal`, or `error`, and give the exact public next step for every non-ready row.

## Review output

Return a compact table with creator, resolved identity, greeting, email readiness, prior-contact state, pricing state, classification, and exact next action. Keep `name_fallback` rows send-ready but visibly warned. Hand send-ready rows to the `mozie-outreach-inbox` skill.
