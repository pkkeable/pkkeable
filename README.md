# Preston Keable

**Operations and risk leader building decision-support tools with AI coding agents.**

My work spans risk programs at Amazon and global supply chain leadership.

I use Claude Code, Antigravity and Codex to build software. I define the problems and requirements, direct implementation, and check whether the results meet those requirements.

## Selected work

### [YourSet Insights](https://github.com/pkkeable/yourset-insights-demo)

A decision-support dashboard for interpreting conflicting health and training signals. It connects observations to an assessment, records the user's decision, and preserves the original evidence for later review. The public demonstration uses synthetic data.

Start with the [walkthrough](https://github.com/pkkeable/yourset-insights-demo#a-short-walkthrough), then explore the [engineering findings](https://github.com/pkkeable/yourset-insights-demo/blob/main/ENGINEERING.md) and [tested capabilities and limits](https://github.com/pkkeable/yourset-insights-demo/blob/main/docs/CAPABILITIES.md).

### [YourSet](https://www.yourset.fit/demo/case-study)

A strength-training app that replans a session when the time available changes. A deterministic engine proposes changes to sets, exercises and pairings, with estimated time savings. The source is private; the public demo runs the real engine on a fictional lifter's session.

I train at home around work and family. When a session ran short, I either spent time deciding what to drop or cut whatever came last.

I defined the problem, the rules the engine follows and the acceptance criteria, and decided what shipped.

Start with the [case study](https://www.yourset.fit/demo/case-study), then [try the demo](https://www.yourset.fit/demo).

### [Yard world](https://github.com/pkkeable/yard-world)

A backyard you can walk through and rearrange in the browser, drawn with three.js from one JSON file and kept fast on integrated graphics. It started as a tool for planning a real yard; the public version uses a made-up sample.

Before it went public, Gemini and ChatGPT each completed separate blind code reviews of what Claude Code wrote, followed by a targeted third review by Gemini. Every bug that reproduced was fixed and validated with testing. A privacy audit found a coordinate in the git history, so the history was rewritten to one clean commit.

I set the requirements, defined the review and audit process, and made the release decisions.

[Try the demo](https://pkkeable.github.io/yard-world/), then read [how it was built and checked](https://github.com/pkkeable/yard-world/blob/main/docs/HOW-IT-WAS-BUILT.md).

### [Velum](https://github.com/pkkeable/Velum)

A privacy-request workflow that runs locally, with individual request review, simulated execution, dated history, and encrypted backup and recovery. The preview uses fictional data and a local fake provider, making the behavior inspectable without claiming live removals.

I set the product direction, privacy boundaries for local execution, acceptance criteria and release decisions. I used Claude Code and Codex for implementation, testing and review.

Start with the [case study](https://github.com/pkkeable/Velum/blob/v0.5.2/docs/CASE_STUDY.md), try the [fictional demo](https://github.com/pkkeable/Velum/tree/v0.5.2#try-the-fictional-demo), or inspect the [release and acceptance evidence](https://github.com/pkkeable/Velum/releases/tag/v0.5.2).

## How I approach the work

I make assumptions explicit, distinguish missing evidence from negative evidence, and require verification of how a system behaves when inputs are incomplete or a workflow fails. For features that use AI, I define what it can propose, how those proposals are checked, and where a person retains the decision.
