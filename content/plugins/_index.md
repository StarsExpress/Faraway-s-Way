---
title: "🔮Agent Plugins🔌"
toc: true
sidebar:
  hide: true
---

- Plugins are the result, not the reason.
- Run a workflow repeatedly, log every friction, then work out with agents what to automate. Some of it becomes a plugin.
- Several mechanisms were deployed through a full semester of course work before having a name or a repo.

> [!USAGE]
> 1. Contour governs itself, Eyeliner, Primer, LinesShines, Blusher, Faraway's Way, and my GitHub home page.
> 2. Blusher enforces itself, Eyeliner, Primer, LinesShines and Contour.
> 3. Georgia Tech's course private repo runs Contour, Blusher and Primer together.

**All four are available on**
<img class="runs-as-logo" src="../images/deepseek_logo.svg" alt="" title="DeepSeek Harness"> DeepSeek Harness |
<img class="runs-as-logo" src="../images/claude_logo.svg" alt="" title="Claude Code"> Claude Code |
<img class="runs-as-logo logo-light" src="../images/python_logo.svg" alt="" title="Python package"><img class="runs-as-logo logo-dark" src="../images/python_logo_dark.svg" alt="" title="Python package"> Python Package

| Name | Version | Role | What it does |
|---|---|---|---|
| **[Contour](#contour)** | <p><a href="https://github.com/StarsExpress/Contour/tags"><img src="https://img.shields.io/github/v/tag/StarsExpress/Contour?sort=semver&label=Latest" alt="Contour latest tag"></a></p> | Skill | **Governs** how agents follow each repo's version control habits, **by one config**. |
| **[Blusher](#blusher)** | <p><a href="https://github.com/StarsExpress/Blusher/tags"><img src="https://img.shields.io/github/v/tag/StarsExpress/Blusher?sort=semver&label=Latest" alt="Blusher latest tag"></a></p>| Hook | **Saves context** in AI coding by enforcing **type hints & clear naming**. |
| **[Eyeliner](#eyeliner)** | <p><a href="https://github.com/StarsExpress/Eyeliner/tags"><img src="https://img.shields.io/github/v/tag/StarsExpress/Eyeliner?sort=semver&label=Latest" alt="Eyeliner latest tag"></a></p>| Skill | Grades PDFs in batch, with **evidence behind every score**. |
| **[Primer](#primer)** | <p><a href="https://github.com/StarsExpress/Primer/tags"><img src="https://img.shields.io/github/v/tag/StarsExpress/Primer?sort=semver&label=Latest" alt="Primer latest tag"></a></p>| Hook | Keeps **private files** out of offline delivery. |

**Model-agnostic, open-weight first:** tested with DeepSeek V4 Pro + V4.1 Flash, GLM 5.3 Flash, Qwen 3.8 Flash, including lightweight tiers. Closed LLMs work too, such as Claude Sonnet + Opus.

## [Contour →](https://github.com/StarsExpress/Contour) {#contour}

Agents answering code review can loop: fix, push, get reviewed again. By default, Contour tells the agent to push once, then report back to you.

That is one link in a chain (branches, commits, PRs, merges, review follow-ups), so one `.contour/` records all of it.

One tool, seven repos, different habits: merge or squash, conventional or free-form commits, agent co-authors required or forbidden.

- Humans, CI (`contour check`) and agents read the same file, so they always align.
- Policy and monitoring, not guardrails: reports departures, never blocks.
- **Stealth mode** — follow an open-sourced repo's habits, without letting `.contour/` enter repo.

## [Blusher →](https://github.com/StarsExpress/Blusher) {#blusher}

Blusher began as a style checker inside LinesShines. After extracting it, I fixed all 11 old violations there instead of keeping a baseline.

Ruff can flag missing type hints, but it won't ask you to spell out an over-abbreviated variable or config name. That ambiguity forces reading more lines of context to infer what's going on. Not ideal for a big complex codebase.
So the plugin Blusher:

- Flags unclear abbreviations, missing type hints, and statement walls.
- Runs as a **CLI** and as a **Stop hook** that tells the agent once.
- Stays standalone — reads no other checker's policy.

## [Eyeliner →](https://github.com/StarsExpress/Eyeliner) {#eyeliner}

> [!USAGE]
> Agents graded 60+ PDFs in about 30 minutes. Each PDF got its own `.md` showing the page, the line and the reason behind every deduction.

Agent code reviews write down not only verdict and feedback, but also traceable quotes to the code and docs.
Why not let grading PDFs have the exact same philosophy, given humans' predefined rubrics:

- Scores outside the rubrics are refused, **and so are scores without evidence**.
- Each rubric may contain detailed items under it.
- A group report is graded once.
- An append-only ledger feeds the Canvas gradebook export.

## [Primer →](https://github.com/StarsExpress/Primer) {#primer}

> [!USAGE]
> Inside an ECE/CS course repo of Georgia Tech GHE,
> Primer checks the student package so that hidden tests, LLM judges and reference material stay out of it.

Inside a private repo, some of its folders must go to outsiders in the form of offline delivery.
However, outsiders must never learn about the rest that shouldn't belong to offline delivery.

Secret scanners look for API keys. Primer looks for your own private content, even when it's copied into a public file.

You may ask: why not split private and public folders into separate repos? Because private and
public sections can't decouple — **their shapes rely on each other to make a product or service work**. Here, Primer:

- Builds the shipped archive and refuses anything under `private/`.
- Six leak detectors, including canary tokens and file hashes.
- **Fails closed:** once installed, a missing policy or unknown key is an error, never a pass.
- Checks the branch you're on; picking the right one is still your call.
