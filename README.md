# AI Prose

AI Prose provides writing rules for chat replies, release notes, documentation, and graphics. Start with [the agent rules](AGENTS.md), then use the examples below to check the result.

## Contents

1. [Quick start](#quick-start)
2. [Writing workflow](#writing-workflow)
3. [Examples](#examples)
4. [Verification checklist](#verification-checklist)
5. [Directory guide](#directory-guide)
6. [Security and contributions](#security-and-contributions)
7. [Formal escalation](docs/FORMAL_ESCALATION.md)
8. [Message size rejection](docs/SMTP_BOUNCE_SIZE_REVIEW.md)
9. [Partner outreach email](docs/PARTNER_OUTREACH.md)
10. [Client advocacy and strategic alignment](docs/CLIENT_ADVOCACY.md)
11. [Optional controlled technical prose](docs/CONTROLLED_TECHNICAL_PROSE.md)

## Quick start

### Codex

1. Read [AGENTS.md](AGENTS.md) and the instructions already in your project.
2. Add the relevant writing sections to your project’s `AGENTS.md`. Merge them with existing guidance so build, test, and security rules stay in place. Follow the instructions that apply to the directory you are working in.
3. Start a fresh Codex session in that directory. Ask for one short example and check it against the [verification checklist](#verification-checklist) before using it in a release or public reply.

OpenAI’s [guide to project instructions](https://learn.chatgpt.com/docs/agent-configuration/agents-md) explains discovery, directory scope, and overrides.

### Other agents

Copy the relevant sections into your agent’s project instructions or paste them at the start of the task. Read them alongside the existing rules for the task. Apply the general sections to ordinary writing and include the Analyze section only for Analyze output. Ask for one short sample so you can verify that the agent applied the rules.

Use this prompt to try the workflow:

```text
Draft a short release update using our writing rules.
Facts: Setup instructions are available. Native installer tests are pending.
Lead with what is available. Put installer status on its own line.
```

## Writing workflow

1. **Identify the reader and task.** Choose the writing rules for the channel, project, and product. These rules guide presentation. Existing security, approval, and access requirements stay in effect.
2. **Put the outcome first.** Describe what the reader can use, what changed, or what you found. Give a material limit or pending check its own sentence. Say it once unless it changes another claim.
3. **Show the evidence.** Distinguish an observed result from an inference. Keep a passing test, a staged artifact, an installation, and a verified live result separate.
4. **Make it easy to read.** Use plain words and short paragraphs. Add clear headings where they help the reader find an answer. Rephrase avoidable compound punctuation and preserve exact identifiers, links, paths, commands, and quotations.
5. **Review the delivered format.** Open the relevant links. Check the words that appear in the final chat bubble, document, or graphic.

For a technical explanation or procedure, choose the [optional controlled language pattern](docs/CONTROLLED_TECHNICAL_PROSE.md) when it suits the reader. It does not replace these general writing rules or certify the output.

## Examples

### Release update

Setup instructions and verified model links are available.

**Windows installer:** Build and acceptance tests are pending.

### Test and deployment status

The candidate passed 12 tests. Deployment is pending.

### Estimate and installer status

The estimate is preliminary. The line items still need reconciliation.

The credit amount remains pending review of the itemized statement.

Installer development is underway. Package tests are pending.

Keep an explicit negative when it changes the meaning. For example: “Do not connect the device until the voltage is confirmed.”

### Observation and inference

**Observed:** The first launch took 18 seconds.

**Possible cause:** Startup work may account for the delay. A controlled comparison would help confirm it.

### Analyze reply

1 video.

At 00:12, the presenter points to the connector. At 00:19, the clip shows it from the side. The caption calls it compact. Connector dimensions remain unverified.

Keep the count and description in chat. Use headings for longer reviews. If the user requests a text file, deliver it separately alongside the chat description.

## Verification checklist

1. Can the reader tell what is available from the first line?
2. Is pending work clearly marked? Does each status match the evidence?
3. Are sources and assumptions easy to distinguish?
4. Is the text easy to scan, with appropriate line breaks and no filler?
5. Are optional dashes and hyphens out of the prose and graphics? Are exact technical strings preserved?
6. If this is Analyze, is the description inline without the legacy labels?
7. Do links open, and does the final rendering preserve the structure?
8. Are authored local clock times formatted as 6 AM or 2:30 PM, with exact quoted and machine timestamps preserved?

For failed email delivery, [check the exact per recipient receipt](docs/SMTP_BOUNCE_SIZE_REVIEW.md) and keep any changed draft for separate approval.

## Directory guide

| File | Use it to |
| :--- | :--- |
| [AGENTS.md](AGENTS.md) | Copy the writing rules into an agent or project |
| [INDEX.md](INDEX.md) and [HTML index](INDEX.html) | Find rules by topic or tag |
| [Formal escalation pattern](docs/FORMAL_ESCALATION.md) | Draft one private escalation with specific remedies and evidence |
| [Client advocacy standard](docs/CLIENT_ADVOCACY.md) | Build a factual client case and keep speculative risk analysis in a separate private review |
| [MINDMAP.md](MINDMAP.md) | See how writing, evidence, and product rules fit together |
| [WIKI.md](WIKI.md) | Import portable Markdown entries into a knowledge base such as WeKnora |
| [Delivery failure fixture](docs/SMTP_BOUNCE_SIZE_REVIEW.md) | Review a size rejection without guessing recipient status or retrying |
| [Partner outreach email](docs/PARTNER_OUTREACH.md) | Draft one relevant message to a complementary provider |
| [QWEN4_IMPLEMENTATION.md](QWEN4_IMPLEMENTATION.md) | Apply and maintain the rules with Qwen 4 35B |

## Security and contributions

Use synthetic examples in public contributions. Keep credentials, personal details, private endpoints, and internal conversation records outside the repo. Report sensitive issues through an appropriate private maintainer channel.

For a rule change, explain the situation it covers, give a synthetic example, and check the agent guide, index, mind map, and wiki for matching language. Keep general rules separate from product rules. The original rules were organized by an Astra swarm subagent.
