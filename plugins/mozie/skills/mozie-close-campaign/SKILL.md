---
name: mozie-close-campaign
description: Reconcile Mozie campaign health, outcomes, deliverables, tracking, invoices, payment obligations, and remaining actions before closeout. Use for reporting, campaign audits, ROI summaries, or safe completion.
---

# Close a Mozie campaign

Produce an evidence-backed closeout and change campaign status only when completion is real.

## Guardrails

- Use only public Mozie `execute` in the active workspace and team. Use `search_docs` only when the current SDK shape is unclear.
- Start with `mcpContext.current`; reject resources outside its workspace and team. Prefer a single `execute` call that paginates all relevant resources.
- Finance is read-only in public self-serve. Never charge, pay, settle, approve payouts, or use managed-operations or admin methods.
- Use the typed campaign update, a stable idempotency key, and a fresh read for any explicitly authorized status mutation.

## Workflow

1. Identify one campaign; ask one consolidated question only if the target is ambiguous. Read its health and ROI aggregates, then paginate the roster, threads, deals, proposals, contracts, deliverables, submissions, reviews, tracking links, invoices, payment obligations, payments, and workflow runs needed to explain exceptions. Do not turn null metrics or reported gaps into estimates.
2. Separate `proposed`, `contracted`, `accrued`, `invoiced`, `paid`, `refunded`, and `failed`; never collapse them into one spend number.
3. Check freshness and contradictions: missing signatures, overdue content, approved-but-unpublished work, broken tracking, unresolved replies, failed workflows, and payment mismatches.
4. Summarize reach, responses, contracted creators, content status, attributable performance, committed spend, paid spend, and unresolved exposure.
5. Mark the campaign complete only when the evidence satisfies its closeout criteria, no unresolved item contradicts completion, and the user explicitly approves the exact status change.
6. Re-read the campaign after any update.

## Report

Return a compact executive summary, creator-level exceptions, financial reconciliation, data-freshness note, and a prioritized remaining-action list. State clearly when the public MCP cannot perform a required finance action.
