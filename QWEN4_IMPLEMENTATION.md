# Qwen 4 35B Writing Checklist

1. Read [the agent rules](AGENTS.md). Decide whether this is ordinary prose, a release note, a graphic, or an Analyze reply.
2. Write one sentence leading with the result or material that is available.
3. Add a short status line when the reader could confuse a candidate with a live release. Use the exact verified state.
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
| Analyze has one short video description | Use “1 video.” on its own line, then the description in chat |
