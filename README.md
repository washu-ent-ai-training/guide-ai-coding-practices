<p align="center"><sub>Washington University in St. Louis</sub></p>

<h1 align="center">AI Coding: Context, Cost, and Responsible Use</h1>

<p align="center"><b>Get better results from AI coding tools while spending less, using less, and staying accountable for your code</b><br>WashU IT Enterprise AI</p>

> [!WARNING]
> **DRAFT.** These are good-practice recommendations for any AI coding tool (Claude Code, Codex, GitHub Copilot, and
> others), and they're still being reviewed. Before you use any AI tool with university data, check
> **[ai.wustl.edu](https://ai.wustl.edu/)**.

---

## Contents

1. [Why context matters](#1-why-context-matters)
2. [Manage context](#2-manage-context)
3. [Use the smallest model that does the job](#3-use-the-smallest-model-that-does-the-job)
4. [Keep costs predictable](#4-keep-costs-predictable)
5. [Code sustainably](#5-code-sustainably)
6. [Code responsibly](#6-code-responsibly)
7. [Quick reference by tool](#7-quick-reference-by-tool)
8. [A one-page checklist](#8-a-one-page-checklist)

## 1. Why context matters

An AI coding tool only knows what's in its **context**: your instructions file, the files it has read, the
conversation so far, and command output. Everything in context is sent to the model on every turn.

| More context than needed means... | Too little context means... |
|---|---|
| Higher cost and slower responses | Guessing about your conventions |
| The model loses track of what matters | Rework and repeated corrections |
| Old mistakes keep influencing new answers | Code that doesn't fit your project |

The goal is **the right context, not the most context.**

## 2. Manage context

### Give it a lasting memory, once

Put stable project knowledge in an instructions file so you don't repeat it every session: build and test commands,
conventions, and "don't" rules. Use **`AGENTS.md`** as the shared file that most agents read, and keep it short.
See the [AGENTS.md guide](https://github.com/washu-ent-ai-training/guide-agents-md).

### Point, don't paste

- **Name the files** that matter (`@src/api/users.ts`) instead of asking the tool to read the whole repository.
- **Paste the error**, not the entire log. Trim long output before sharing it.
- **Ask for a plan first** on anything non-trivial. A short plan is cheaper to fix than a wrong implementation.

### One task, one conversation

- **Start a fresh conversation** when you switch tasks. Old context from a finished task only gets in the way.
- **Compact long conversations** when they drift, or start over with a better prompt.
- **If you've corrected the same thing twice**, stop. Clear the conversation and write one clearer prompt, or add the rule to your instructions file.

### Delegate big searches

Some tools can hand a broad search to a **subagent** that works in its own context and returns only the answer. Use
this for "find every place we call X" style work, so the details don't fill your main conversation.

### Give it a way to check itself

A test command, a linter, or an expected output lets the tool verify its own work instead of guessing, which means
fewer rounds and less wasted context.

## 3. Use the smallest model that does the job

Most tools offer model families in three sizes. Names change often, so think in tiers:

| Tier | Good for | Examples of the tier |
|---|---|---|
| **Small and fast** | Routine edits, renames, boilerplate, simple tests, summaries, commit messages | "mini," "nano," "Haiku," "Flash-Lite" models |
| **Standard** | Most everyday coding: features, bug fixes, refactors within a module | The default model in most tools |
| **Large or high reasoning** | Hard debugging, architecture, changes across many files, tricky concurrency or security work | "Pro," "Opus," or high reasoning-effort settings |

**Recommendations**

- **Start with the default or a smaller model**, and step up only when the task needs it.
- **Use high reasoning effort sparingly.** It helps on hard problems but costs more and is slower.
- **Plan big, build small:** use a larger model to plan a complex change, then a smaller one to carry out the steps.
- **Match the model to the step**, not the project. A large model for a one-line fix wastes money and energy.

## 4. Keep costs predictable

| Habit | Why it saves |
|---|---|
| Keep instruction files short | They're sent on every turn |
| Turn off integrations (MCP servers, plugins) you aren't using | Each one adds to every request |
| Start fresh conversations between tasks | Long histories are re-sent each turn |
| Ask for concise output ("just the diff," "three bullets") | You pay for output, too |
| Don't regenerate repeatedly; refine the prompt instead | Each retry costs a full request |
| Review usage regularly | Most tools show usage or remaining allowance; check it weekly |
| For scripts and pipelines, set limits | Cap turns, tokens, or budget so a loop can't run away |

If your department pays for usage (for example through the [WashU AI API](https://github.com/washu-ent-ai-training/guide-washu-ai-api)),
these habits translate directly into lower bills.

## 5. Code sustainably

AI models use real computing power and energy. The habits that cut cost also cut energy use.

- **Right-size the model.** Smaller models use far less compute for routine work.
- **Avoid waste.** Don't regenerate answers you won't use, don't leave agents looping unattended, and stop runs that have gone off track.
- **Reuse instead of re-asking.** Save good prompts, snippets, and instructions so you don't recreate them.
- **Keep context lean.** Less input means less processing on every turn.
- **Batch related questions** into one well-structured request instead of many small ones.
- **Write maintainable code.** Clear, tested code needs fewer AI-assisted fixes later. Sustainable software is also *maintainable* software.

## 6. Code responsibly

**You're accountable for every line you commit, whoever or whatever wrote it.**

| Do | Why |
|---|---|
| **Read and understand generated code** before you run or merge it | AI output can be confidently wrong |
| **Test it**, including edge cases and failure paths | Passing the happy path isn't enough |
| **Check every new dependency**: real, maintained, and suitably licensed | Tools can suggest packages that don't exist, and attackers register look-alikes |
| **Review for security**: input validation, secrets, permissions, injection | Generated code repeats common mistakes |
| **Keep secrets and regulated data out** of prompts, repositories, and logs | Whatever the tool reads is sent to the model |
| **Use the minimum data needed** for the task | Less exposure for anything you want to protect, and better answers |
| **Delete chats and sessions when you're done** | Transcripts keep what the tool read; don't keep them longer than needed |
| **Treat outside content as untrusted**: cloned repos, web pages, issues | They can contain instructions aimed at the AI |
| **Be transparent** about AI assistance where your team, course, publisher, or sponsor expects it | Norms and policies differ by context |
| **Respect licenses and attribution** | Don't paste in code you don't have the right to use |
| **Keep learning the fundamentals** | You need to understand the code to review it |

Check **[ai.wustl.edu](https://ai.wustl.edu/)** for which tools are approved for your data, and follow your IRB
protocol, data use agreements, and course policies.

## 7. Quick reference by tool

| Goal | Claude Code | Codex |
|---|---|---|
| Project instructions | `CLAUDE.md` (import `@AGENTS.md`) | `AGENTS.md` |
| See what's using context | `/context` | `/status` |
| Shrink a long conversation | `/compact` | `/compact` |
| Start fresh | `/clear` | `/new` |
| Change model or effort | `/model`, `/effort` | `/model` |
| Plan before coding | Plan mode (`Shift+Tab`) or `/plan` | `/plan` |
| Check usage | `/usage` | `/usage` |

For GitHub Copilot, see the [GitHub Copilot guide](https://github.com/washu-ent-ai-training/guide-github-copilot).
Tool-specific details: [Claude Code Tips](https://github.com/washu-ent-ai-training/guide-claude-code-tips) ·
[Codex Tips](https://github.com/washu-ent-ai-training/guide-codex-tips).

## 8. A one-page checklist

**Before you start**
- [ ] Short, current `AGENTS.md` with commands and rules
- [ ] Clean `git status`, on a branch
- [ ] Sensitive files outside the project folder

**While you work**
- [ ] One task per conversation; plan first for big changes
- [ ] Point to files instead of loading everything
- [ ] Smallest model that does the job; step up only when needed
- [ ] Stop and reset after two failed corrections

**Before you commit**
- [ ] Read the diff and understand it
- [ ] Tests and linters pass
- [ ] New dependencies checked
- [ ] No secrets or regulated data added
- [ ] Old chats and sessions deleted

---

<p align="center"><sub><b>DRAFT</b> · WashU IT Enterprise AI · Washington University in St. Louis<br>
Good-practice recommendations; WashU policy and your agreements govern. Read-only. For WashU internal use; see <a href="LICENSE">LICENSE</a>.</sub></p>
