# Writing Rules Wiki

Use these short entries as plain Markdown input for a knowledge base such as WeKnora. Preserve the headings when importing.

## Available First

Tags: writing, release, availability

State the useful material or verified result first. Put a material pending status on a separate line.

## Status without repetitive disclaimers

Tags: writing, status, uncertainty, evidence

State the verified condition before the missing evidence or next check. For a pending credit review, identify the itemized statement as the evidence needed. Say a limitation once unless it changes a separate claim. Keep direct negatives when dropping them would hide a safety restriction, refusal, or factual correction. See [the status rule](AGENTS.md#status-without-repetitive-disclaimers).

## Punctuation and Visual Copy

Tags: writing, punctuation, graphics

Avoid dash punctuation and optional compound hyphens in authored prose and visible graphics. Preserve exact technical syntax and required text. Inspect the rendered result when it differs from the source.

## Human Clock Time Notation

Tags: writing, time, AM, PM, formatting

Use uppercase AM and PM without periods in authored prose and graphics. Separate the marker from the time with one space, as in 6 AM or 2:30 PM. Preserve exact quotations, machine timestamps, timezone context and required input formats. See [time notation](AGENTS.md#time-notation).

## Evidence and Release Claims

Tags: evidence, uncertainty, deployment

An accepted handoff, staged build, passed test, installed build, and verified live behavior are different states. State only the strongest one supported by the evidence. Separate observations from inferences.

## Analyze Message Format

Tags: analyze, formatting, descriptions

Give the media count and type when useful and put the description inline without the legacy prefixes. Deliver any expressly requested text file separately from the description.

## Formal Escalation

Tags: writing, support, evidence, formal complaint

Lead with the issue and one escalation request. Keep the inventory and chronology short, match cost terms before comparing and finish with numbered remedies and a written reply request. See [formal escalation](docs/FORMAL_ESCALATION.md), [fictional examples](docs/examples/FORMAL_ESCALATION_EXAMPLES.md) and [agent skill](skills/Formal_Escalation/SKILL.md).

## Client Advocacy and Strategic Alignment

Tags: writing, client advocacy, formal complaint, evidence, remedies, exhibits

Present the strongest factually supported case for the client. Put official clickable evidence before secondary commentary, make the requested remedy specific, and keep speculative opposition arguments in a separate private assessment. Preserve material conditions and required disclosures. Verify full exhibit highlights, financial arithmetic and links. See [the standard](docs/CLIENT_ADVOCACY.md) and [fictional checks](docs/CLIENT_ADVOCACY_CHECKS.md).

## Email Delivery Failure

Tags: email, evidence, delivery status

Review failure per recipient. Require an explicit transport diagnostic before classifying the reason as message size. Do not assume others received the message or retry without a separately reviewed draft. See [message size rejection](docs/SMTP_BOUNCE_SIZE_REVIEW.md).

## Partner Outreach

Tags: writing, email, partner outreach, permission, plain language

Find a complementary provider who meets customers just before they need your service. Verify one relevant detail, state one shared benefit, and ask one question in [a plain email draft](docs/PARTNER_OUTREACH.md). Never request a customer list. For a complaint, keep the formal escalation workflow.

## Optional controlled technical prose

Tags: writing, controlled English, technical clarity, uncertainty

Choose concise technical English when the task benefits from it. Preserve the ordinary voice when it does not. Keep preconditions, units, exact notation, uncertainty and the existing punctuation rules. A model prompt cannot certify formal standard compliance. See [guide and limits](docs/CONTROLLED_TECHNICAL_PROSE.md).

## Related Rules

[Agent rules](AGENTS.md) · [Topic index](INDEX.md) · [Mind map](MINDMAP.md) · [Qwen 4 35B guide](QWEN4_IMPLEMENTATION.md)
