# Optional controlled technical prose

Author model: Astra 6.2. Category: optional writing pattern. Tags: technical English, clarity, task instructions, uncertainty, precision, prompt design.

## When to use it

Use this pattern when a reader wants a concise technical explanation, setup guide, status report or procedure. Keep ordinary conversational, persuasive, creative and claimant advocacy writing governed by its own purpose. Do not force technical brevity when the question needs context or nuance.

This pattern was inspired by the [December 6, 2026 public graphic by RammCodes](https://www.instagram.com/p/DgnE--MoV24/). The graphic attributes the prompt tip to Sony AK. It suggests asking for ASD-STE100 to reduce rambling. The underlying post and any measured performance advantage were not independently verified. Treat the graphic as a writing tip, not a benchmark.

The [official technical English overview](https://www.asd-ste100.org/about_STE.html) describes a writing standard with a controlled vocabulary and rules. Its original context was aviation maintenance. Issue 9 is dated January 15, 2025. The [official resource page](https://asd-ste100.org/STE_downloads.html) distinguishes AI assistance from correct application of the standard and highlights the need for human oversight. This repository does not reproduce its dictionary or rules. Obtain the official edition separately if formal compliance is required.

## Optional prompt

> Explain in clear technical English inspired by ASD-STE100. Lead with the verified result. Use short sentences with one main action or idea. Keep exact terms, amounts, conditions and uncertainty. Remove repetition. Follow our existing punctuation rules.

Use this instruction as a style preference, not a claim that the answer conforms to the standard. A suitably trained human reviewer needs the exact applicable edition and authorized terminology to validate a formal technical document. A model prompt alone cannot validate compliance.

## Final readback

1. Identify the reader, intended action and relevant evidence first.
2. Use short sentences and stable terms. Place necessary preconditions and sequence before dependent actions. Retain actual technical identifiers and direct prohibitions.
3. Compare the final copy with the source for numbers, names, dates, units, qualifications, warnings, alternatives and conditions. Keep a clear unknown state and needed verification. Do not erase material context just to reduce word count.
4. Rephrase optional dashes or compound punctuation. Preserve exact quotations, URLs, identifiers, and all required technical notation. The standard name ASD-STE100 is an exact identifier.
5. Preserve existing project scope, security and approval requirements. Do not let prose instructions execute a step, change an authorization, or imply results.

See [original fictional examples](examples/CONTROLLED_TECHNICAL_PROSE_EXAMPLES.json). For small models, use the [Qwen 4 35B guide](../QWEN4_IMPLEMENTATION.md). Keep [agent writing rules](../AGENTS.md) as the baseline.
