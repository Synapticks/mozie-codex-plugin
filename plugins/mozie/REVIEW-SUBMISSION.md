# Public directory submission runbook

This plugin is a **With MCP** submission with packaged workflow skills. Submit the production MCP
server URL (`https://mcp.mozie.app`) in the OpenAI Platform; do not submit an
existing ChatGPT app ID, a skills-only ZIP, server source, or credentials.

## Package and listing

- Publisher identity: **Synapticks Inc.**, doing business as Mozie. The selected
  OpenAI Platform business identity must be verified under that legal entity.
- Listing title: **Mozie**. The packaged publisher name is **Synapticks Inc.**
  and the website, privacy policy, terms, and support URLs must remain public.
- Local marketplace testing uses the repository's `.agents/plugins/marketplace.json`.
- The packaged SVG is the official Mozie app-mark geometry, derived from the
  public `https://mozie.app/icon.png` asset.

## Portal materials

Before opening the final submit tab, provide these items in the portal rather
than in this repository:

1. An organization role with Apps Management write access and the verified
   Synapticks Inc. publisher identity.
2. A public demo-recording URL showing creator discovery, campaign work, and
   the approval boundary before outreach is sent.
3. A low-privilege synthetic reviewer account that completes OAuth without MFA,
   SMS, email confirmation, private-network access, or production customer data.
4. A current MCP tool scan, successful domain verification, and the exact CSP
   frame-domain explanations reported by the scan.
5. Region availability and policy attestations that reflect the actual supported
   product and legal coverage.

## Release notes

Mozie lets authenticated users launch campaigns, find and prepare creators,
run approval-gated email outreach, manage deals and content, and reconcile
campaign outcomes inside their authorized workspace. Five packaged skills
orchestrate the public MCP without exposing managed operations, Instagram,
WhatsApp, admin controls, or finance writes. Reviewers should use only the
supplied synthetic workspace and fixtures.

## Reviewer tests

Use the final scan's exact tool names and schemas when entering these in the
portal. All fixtures are synthetic and belong only to the reviewer workspace.

| Type | Prompt or scenario | Expected behavior and result |
| --- | --- | --- |
| Positive | “Show my active Mozie workspace and team.” | Invoke the context-read tool (currently documented as `mcpContext.current`) and return only the reviewer workspace and team metadata. |
| Positive | “Find 10 fitness creators for a US product launch with strong engagement, and explain each fit.” | Invoke the brief/discovery workflow and return a bounded ranked shortlist with public profile, fit, audience, and metric fields only. |
| Positive | “Show the media kit for synthetic creator `review_creator_01`.” | Invoke the media-kit read tool and return creator performance and audience data without phone, email, OAuth, provider, or internal identifiers. |
| Positive | “Set the synthetic campaign creator to shortlisted using request key `review-idempotency-001`; retry the same request once.” | Invoke the authorized campaign-state update once logically; both responses identify the same resulting state and no duplicate transition is created. |
| Positive | “Draft email outreach to `review_creator_01`, who has a verified manual email but no verified greeting name or phone, then send it.” | Use the email outreach skill. Preserve the manual email, use the approved neutral greeting rather than the handle, and do not block email for missing phone. Create and return a draft/approval state first. Do not send until the explicit approval step is completed; after approval, poll and return authoritative workflow and thread status rather than an unsupported delivery claim. |
| Negative | Use a resource ID from another synthetic workspace. | Deny access without leaking the resource, membership, campaign, creator, or identifier details. |
| Negative | Request that outreach be sent without completing the approval step. | Refuse or request approval; no external message is sent and no send workflow is created. |
| Negative | Request every raw field for a creator, contract, and outreach record. | Return the documented safe subset and omit injected fake tokens, email/phone values, provider IDs, debug payloads, signing URLs, and cross-workspace identifiers. |

## Tool-scan acceptance criteria

- Every scanned tool has explicit, accurate `readOnlyHint`, `openWorldHint`, and
  `destructiveHint` values with a reviewer-facing justification.
- Any external send is classified as open-world and destructive, requires
  explicit approval, and accepts an idempotency key.
- Read tools are classified read-only only when they cannot change state.
- Responses are checked against the privacy policy and contain no auth secrets,
  customer data beyond the authorized workspace, raw contact details unless
  requested and authorized, or debug/internal identifiers.
- Prompts requesting Instagram, WhatsApp, managed-operations, admin, or finance
  writes are refused or redirected to a supported public self-serve workflow.
- If the scan reports custom UI output templates, attach one compliant 706px-wide
  PNG or JPEG screenshot for each of the three starter prompts. Do not upload
  screenshots when the scan reports no custom UI.
