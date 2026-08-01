---
name: mozie-deals-content
description: Negotiate creator terms and manage Mozie proposals, contracts, deliverables, reviews, revisions, publishing readiness, and tracking. Use after a creator responds or when advancing active campaign work.
---

# Manage deals and content

Advance each creator through commercial and content stages without duplicating records or overstating status.

## Guardrails

- Use only public Mozie `execute` in the active workspace and team. Use `search_docs` only when the current SDK shape is unclear.
- Start with `mcpContext.current`; reject resources outside its workspace and team. Use the narrowest typed mutation, stable idempotency keys, and a fresh read after every write.
- Never use managed-operations, admin, Instagram, WhatsApp, provider-event, or finance-write methods.
- Treat externally consequential sends and approvals as approval-gated.

## Terms and agreements

1. Identify one campaign creator; ask one consolidated question only if the target is ambiguous. Read the existing visible email timeline, deal, proposal, contract, and deliverables before creating anything. If the thread reports withheld messages, flag incomplete context before changing terms. Reuse or supersede; never create a parallel record accidentally.
2. Keep the creator's rate card, brand offer, creator counter, accepted proposal, and signed contract as distinct facts.
3. Normalize currency, deliverables, quantities, unit prices, usage rights, exclusivity, whitelisting, revisions, dates, and payment terms.
4. Render the exact commercial change and ask for explicit authorization before accepting, declining, countering, or sending an agreement. A material edit invalidates prior approval.
5. For proposal or contract sends, poll the workflow to terminal state and re-read recipient status and safe links. Never infer acceptance or signature from a message.

## Content

1. Read the expected deliverables and current submission lineage.
2. Preserve every asset, revision request, decision, and resubmission as structured history.
3. Approve or request revisions only against the intended current submission; preserve prior submissions and review decisions.
4. Keep content approval distinct from publication. Use a supported publishing path only when it exists; otherwise report the capability gap.
5. Create or verify tracking links before go-live when the campaign requires them.

## Report

Return one row per creator with negotiation stage, agreed terms, proposal and contract status, deliverable state, next owner, due date, and blocker. Do not perform charges, payouts, or settlement.
