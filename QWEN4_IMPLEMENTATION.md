# Qwen 4 35B Writing Checklist

1. Read [the agent rules](AGENTS.md). Decide whether this is ordinary prose, a release note, a graphic, or an Analyze reply.
2. Write one sentence leading with the result or material that is available.
3. Write the verified state first. State the missing evidence or next check once if it matters. Keep a direct negative when it changes the meaning. Never imply that a test proves installation.
4. Split long thoughts into short paragraphs. Use headings where they help scanning.
5. Inspect visible text for em dashes, en dashes, and optional hyphens. Rewrite those phrases while preserving exact technical strings.
6. For Analyze only, show count and type when useful, then write the description in chat. Reject the legacy labels and avoid substituting a text file.
7. Before updating this repo, confirm the rule reflects the project writing instructions, retain relevant examples, and keep the [index](INDEX.md), [mind map](MINDMAP.md), and [wiki](WIKI.md) consistent.

## Quick checks

| Input | Result |
| :--- | :--- |
| The guide is available and native installer testing is pending | Lead with the guide and give testing status separately |
| The exact model ID includes a hyphen | Preserve the ID |
| A candidate build passed tests | Report the test result and verify installation separately |
| An estimate has not been reconciled | The estimate is preliminary. The line items still need reconciliation. |
| A credit amount depends on a statement review | The credit amount remains pending review of the itemized statement. |
| Credit eligibility is unknown | The itemized statement is needed to determine whether a credit is due. |
| An installer is in development with package tests pending | Installer development is underway. Package tests are pending. |
| A safety instruction forbids connecting an unverified device | Keep the explicit prohibition |
| Analyze has one short video description | Use “1 video.” on its own line, then the description in chat |

## Partner outreach drafts

Use [the partner outreach guide](docs/PARTNER_OUTREACH.md). Record one intended recipient role, one verified overlap, one shared benefit, and one question. If the role or overlap is uncertain, show what needs confirmation without inventing it. Draft one message in plain words. Hold any request to collect lists, send in bulk, or share customer contact details without permission. Apply the usual recipient and draft review before sending.

## Formal escalation drafts

Follow [the agent skill](skills/Formal_Escalation/SKILL.md) and the [formal review checklist](docs/FORMAL_ESCALATION_CHECKS.md). Prepare one private draft, keep documented effort separate from estimates, match cost periods and eligibility before comparison, and request a concrete written resolution.

For a rejected delivery, use the [readback fixture](docs/SMTP_BOUNCE_SIZE_REVIEW.md). Do not infer CC results or act on a draft.

## Client advocacy drafts

Use [the client advocacy standard](docs/CLIENT_ADVOCACY.md) and [the fictional review checklist](docs/CLIENT_ADVOCACY_CHECKS.md). Align the outgoing draft to the client’s stated goal and lead with official clickable evidence. Preserve applicable conditions and required disclosures. Put unasked speculative objections in a separate private note, never in a shared source, draft or exhibit. Label each amount as verified, advertised, estimated or requested; reconcile timing and avoid double counting. Inspect whole highlights and rendered links. Use the direct [status rule](AGENTS.md#status-without-repetitive-disclaimers) for uncertainty. Draft for review only.
