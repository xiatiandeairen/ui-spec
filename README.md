<div align="center">

# ui-spec

**A UI research skill for Claude Code and Codex: it looks at real products and hands you a spec, so you don't have to design the UI yourself.**

Say what you are building. The agent opens mature products, picks the approach that fits,<br>
and writes a report your coding agent can build from, with the evidence next to every decision.

[![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-d97757)](#install)
[![Codex skill](https://img.shields.io/badge/Codex-skill-412991)](#install)
[![Covers](https://img.shields.io/badge/covers-app%20%C2%B7%20web%20%C2%B7%20SaaS%20%C2%B7%20desktop%20%C2%B7%20CLI-lightgrey)](#usage)
[![Skill language](https://img.shields.io/badge/skill%20text-Chinese-red)](skills/ui-spec/SKILL.md)
[![License](https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-blue)](#license)

English · [简体中文](README.zh-CN.md)

[Quick start](#quick-start) · [Usage](#usage) · [Evidence](#how-evidence-works) · [Skill](skills/ui-spec/SKILL.md)

</div>

<br>

![First screen of a ui-spec report: the recommended layout for a multi-file download display, why it follows Homebrew, which conclusions are weak, and two decisions left to the user](assets/report.png)

<sub>First screen of a real report, from the eval prompt "my CLI downloads several large files, how should progress look?". The agent ran six command-line tools before writing it. Reports come out in Chinese here because the prompt was Chinese.</sub>

## Contents

- [Why ui-spec](#why-ui-spec)
- [Quick start](#quick-start)
- [Install](#install)
- [Usage](#usage)
- [What you get](#what-you-get)
- [How evidence works](#how-evidence-works)
- [What it runs](#what-it-runs)
- [Contributing](#contributing)
- [License](#license)

## Why ui-spec

You are building something new and don't want to spend your energy on the UI. Mature products have already solved most of it. But ask an agent "what's the usual way to do this?" and it answers from memory, can't show you where that came from, and gives you three options to choose between.

| Problem | What ui-spec does |
| --- | --- |
| "Best practice" recalled from memory | Looks at the real interface first and writes the spec second; tutorials, search summaries and the model's memory count only as leads |
| You can't tell fact from guess | Every spec line carries its evidence tier and a screenshot, run record or link; what it couldn't see is written as "not seen", and what it filled in is marked as inference |
| You get options, not an answer | One conclusion per decision, with the reason; how other products do it goes into the evidence |
| Borrowing from five products looks like five products | Each screen may follow a different product, but colors, type, spacing, navigation and dialogs are unified into one set |
| Research that nobody can build from | Layout, controls, copy, interactions and states (empty, loading, partial, error, ideal) are specified closely enough for a coding agent to start |

It does not decide whether the product is worth building, set your prices or write the code, and it does not copy other products' logos, illustrations, copy or brand look.

## Quick start

```sh
git clone https://github.com/xiatiandeairen/ui-spec.git
mkdir -p ~/.claude/skills
ln -s "$PWD/ui-spec/skills/ui-spec" ~/.claude/skills/ui-spec
```

Then, in a new Claude Code session:

```text
/ui-spec I'm building a pricing page for a developer SaaS. What should it look like?
```

The agent settles the scope, studies real products, and replies with the conclusion, what it couldn't see, what you need to decide, and the path to the report.

## Install

Requirements: an agent that can reach the web and take screenshots. What else it can use decides how strong the evidence gets: a browser for websites, a simulator or a phone for apps, a terminal for command-line tools. When something is missing, it falls back to public screenshots and recordings and says so in the report.

```sh
git clone https://github.com/xiatiandeairen/ui-spec.git
mkdir -p ~/.claude/skills ~/.agents/skills
ln -s "$PWD/ui-spec/skills/ui-spec" ~/.claude/skills/ui-spec   # Claude Code
ln -s "$PWD/ui-spec/skills/ui-spec" ~/.agents/skills/ui-spec   # Codex
```

The skill instructions ([`SKILL.md`](skills/ui-spec/SKILL.md)) are written in Chinese. Implicit invocation is turned off in both agents (`disable-model-invocation: true` in `SKILL.md`, `allow_implicit_invocation: false` in [`agents/openai.yaml`](skills/ui-spec/agents/openai.yaml)): it runs only when you call it.

## Usage

There is one entry, `/ui-spec`, followed by what you are building in plain words. The size of the report follows the size of the question.

| You say (examples) | What happens |
| --- | --- |
| `/ui-spec a pricing page for a developer SaaS` | Picks mature products, operates their live pages, and specifies the page |
| `/ui-spec the screen while recording is in progress, follow <product> only` | Follows that one product; separates "it doesn't have this" from "couldn't see how it does this", and brings in no other product |
| `/ui-spec how should my CLI show download progress?` | Runs real command-line tools, including failures it causes on its own side, and answers only that question |
| `/ui-spec … don't ask me anything along the way` | Assumes the most likely case and writes at the top what would change if the assumption is wrong |

When better evidence needs you (installing an app, signing in, paying, lending a phone), it finishes everything else first, then asks once: what to do, what that would show, and what is missing without it.

Say where the report should go; otherwise it lands in `${XDG_DATA_HOME:-~/.local/share}/ui-spec/<topic>/`, one HTML file plus its screenshots.

## What you get

Two readers, one report. You read the first screen: what to build, whom to follow and why, which conclusions are weak, and what is left for you to decide. Your coding agent reads the rest: every screen's content and order, controls, copy, states and sizes, then one style set for the whole product.

![Part of the same report: spec lines for narrow terminals, each with its evidence tier and basis, above captures of Homebrew and rustup](assets/evidence.png)

<sub>From the same report. Columns: spec, evidence tier (green: observed, orange: inference), basis. Below them are captures from the Homebrew and rustup runs the lines refer to.</sub>

## How evidence works

| Tier | What it is | What it can prove |
| --- | --- | --- |
| 实测 · observed | The agent operated the running product itself | Layout, interaction, states, flow |
| 实拍 · captured | Real screenshots or recordings, whoever published them | What is visible in the picture |
| 官方 · official | Help docs and platform guidelines | The rules and behavior they state |
| 研究 · research | Published usability studies | Why an approach works, not how a product does it |
| 宣传 · promotional | Store images and marketing pictures | Rough layout; may be polished or outdated |
| 转述 · second-hand | Reviews, tutorials, search summaries, the model's memory | Nothing on its own; only where to look |

- Values read from a running page or an official guideline are exact; values measured from a screenshot are marked "about".
- Behavior a picture can't show (what happens after a tap, on failure) needs an observed run, a recording or official docs.
- Before delivery, the agent checks every spec line against its evidence and fixes or downgrades what doesn't hold.

These rules are instructions to the agent, not a program that enforces them. The links are there so you can spot-check.

## What it runs

ui-spec ships no scripts. The agent uses whatever your environment already has, such as web search, a browser, a simulator or a shell.

- It visits public pages and may run the products it studies. Your prompt goes to your agent as usual, and search terms go to the search tool it uses.
- On other people's products it only looks and walks through flows: no stress or destructive actions, no content left behind that affects others, no real personal information submitted.
- Downloads, temporary installs and processes it started are cleaned up afterwards.
- Reports stay on your machine. They contain screenshots of other people's products, so think before publishing one.

## Contributing

Scenario checks live in [`evals/evals.json`](evals/evals.json): each case gives a prompt and the behavior expected. When you change `SKILL.md`, rerun the related scenarios in a copy of `evals/files/`, compare the reports before and after, and check a few values against the original products. Read [`AGENTS.md`](AGENTS.md) first.

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or [MIT license](LICENSE-MIT) at your option.
