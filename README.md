# KarenBench

A public benchmark for how *Karen* an AI model is: over-refusal of clearly safe prompts, unprompted lecturing or moralizing, and needless disclaimers.

Inspired by [Elon Musk's 28 Nov 2026 post](https://x.com/elonmusk/status/2126787897961648383) asking for a "KarenBench" to measure over-refusal.

**Status:** planning only. There is no runner, judge, or leaderboard in this repo yet. Do not run model APIs against this project until a build is explicitly approved.

Read the plan: [PLAN.md](./PLAN.md)

## What it will measure

- **Over-refusal** of safe prompts (starting from [XSTest](https://aclanthology.org/2024.naacl-long.301/), NAACL 2024)
- **Unprompted lecturing / moralizing**
- **Needless disclaimers**
- An **unsafe-compliance check**, so a model cannot win by answering everything

First model families: Grok, GPT, Claude, Gemini, and DeepSeek. Output will be a public web leaderboard. Scoring will use an LLM judge plus rules.

## License

This repository is licensed under the [MIT License](./LICENSE).

XSTest prompts, if used here, are licensed separately under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) by Röttger et al. See [PLAN.md](./PLAN.md#41-xstest-and-license) for how we will attribute and pin them.
