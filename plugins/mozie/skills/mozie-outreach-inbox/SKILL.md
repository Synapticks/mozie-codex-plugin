---
name: mozie-outreach-inbox
description: Draft, review, approve, send, and verify personalized creator email in Mozie, then triage and reply to campaign inbox threads. Use for first-touch email, bulk email, follow-ups, inbox review, or creator replies. Public self-serve outreach is email-only.
---

# Run email outreach and inbox

Move campaign email safely while preserving exact thread context and delivery truth.

## Boundary

- Use only public Mozie `execute` in the active workspace and team. Use `search_docs` only when the current SDK shape is unclear.
- This skill is email-only. Never automate Instagram DMs, WhatsApp, managed operations, provider events, or finance writes.
- Start with `mcpContext.current`. Never switch context implicitly or act on a resource outside the active workspace and team.
- Prefer one `execute` call for pagination, polling, and verification. Use a stable idempotency key per campaign, creator, email destination, and message version.
- Use tenant-scoped readiness reads, then treat the public draft operation's structured exclusions and blockers as authoritative. Do not bypass a blocker with generic CRUD or hidden metadata.

## First touch

1. Run the readiness checks from the `mozie-prepare-creators` skill. Exclude opt-outs, duplicates, prior contact, partial history, invalid recipients, open negotiations, and conflicting workflows. A missing human name is a warning, not an email blocker, when the campaign permits its neutral greeting fallback.
2. Re-read the creator, resolved email and provenance, campaign, complete visible email timeline, template, and sending connection immediately before drafting. A nonzero `withheldMessageCount` makes cross-channel history incomplete and cannot license a first touch.
3. Render the exact recipient, subject, body, greeting, and sender. Use verified greeting name, workspace display name, verified profile name, then the campaign-approved neutral fallback such as `there`; never use a handle as a first name. Do not require a phone, Instagram identity, or WhatsApp state for email. Do not add a campaign link unless the user or approved template explicitly requires it.
4. Create approval-gated drafts with `campaigns.startOutreach` or
   `campaigns.bulkEmail`, as appropriate. Read the returned
   `approvalRequests` record and present its exact recipient count, exclusions,
   representative personalized messages, and approval scope. A blocked or
   excluded row is not a draft and must not be counted as contacted.
5. Stop for explicit approval. Approval binds the exact recipients and message version; any material edit requires fresh approval.
6. After approval, approve that exact request through `approvalRequests`; never synthesize approval. Poll workflow runs to a terminal state and re-read persisted thread messages.
7. For bulk outreach, retain per-recipient results. Retry only rows proven failed before provider handoff; never replay successful or ambiguous rows as a batch.
8. Report provider or external message IDs when available. `waiting_for_approval`, `queued`, `sent`, and `delivered` are distinct states.

## Inbox and replies

1. List threads and messages page-by-page so pagination metadata is preserved. Prioritize creator-replied threads awaiting the brand. Treat a nonzero `withheldMessageCount` as partial context and say so.
2. Classify each inbound as interested, question, rate or terms, decline, contact handoff, auto-reply, or ambiguous.
3. Draft from the complete creator and thread context. Preserve prior promises, terms, and channel history.
4. Show a compact review table. Obtain explicit approval immediately before sending.
5. Send in the existing canonical thread, poll to terminal state, and verify the persisted outbound message.

On timeout or ambiguous failure, reuse the same idempotency key and inspect the workflow and persisted thread before retrying. Do not mint a new key until a terminal state proves there was no provider handoff. For corrected content after a definitive failure, obtain fresh approval and use a new message-version key. Respect server cooldowns and `Retry-After`.

## Report

Return counts for drafted, awaiting approval, sent, delivered when known, failed, replied, excluded, and still actionable, with exact remediation for every blocker.
