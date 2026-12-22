---
title: "💄Agent Plugin Kit"
toc: true
sidebar:
  hide: true
---

A makeup kit for repositories: each product has one job, and each works on its own.

| Plugin | Job | Runs as |
|---|---|---|
| [Primer](#primer) | Guard what leaves a repository | Claude Code plugin · Python package |
| [Contour](#contour) | Declare and check version control habits | Claude Code & DeepSeek Harness plugins · Python package |
| [Blusher](#blusher) | Check Python format, style and names | Claude Code & DeepSeek Harness plugins · Python package |
| [Eyeliner](#eyeliner) | Grade written assignments by rubric | Claude Code & DeepSeek Harness plugins · Python package |

## Primer

**Problem:** a repository stays private, some of its folders go to outsiders, and they must never learn about the rest.

- Builds the shipped archive and refuses anything under `private/`.
- Six leak detectors, including canary tokens and file hashes.
- **Fails closed:** a missing policy or unknown key is an error, never a pass.

[GitHub →](https://github.com/StarsExpress/Primer)

## Contour

**Problem:** a linter can check a commit message, but not how this repository wants work to land.

- One TOML policy covers branches, commits, pull requests and merges.
- Humans, CI (`contour check`) and agents read the same file, so they can't disagree.
- Reports departures without ever blocking the agent.

[GitHub →](https://github.com/StarsExpress/Contour)

## Blusher

**Problem:** code can pass a formatter and still not read the way it should.

- Adds rules Ruff and Black don't state, such as statement walls and unclear abbreviations.
- Runs as a CLI and as a Stop hook that tells the agent once.
- Standalone: reads no other checker's policy.

[GitHub →](https://github.com/StarsExpress/Blusher)

## Eyeliner

**Problem:** agent grading is only trustworthy if every score can be traced to the work.

- Scores outside the rubric are refused, and so are scores without evidence.
- A group report is graded once; an append-only ledger feeds the Canvas gradebook export.
- Pairs with Primer for the coding half of an assignment.

[GitHub →](https://github.com/StarsExpress/Eyeliner)
