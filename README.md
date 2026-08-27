<div align="center">

<img src="docs/logo.png" width="120" alt="JobLedger">

# JobLedger

**The job search, with a record.**

[Download for Windows](https://github.com/Forgebotica/JobLedger/releases/latest) ·
[jobledger.forgebotica.com](https://jobledger.forgebotica.com) ·
[Demo video](https://youtu.be/JtwXZTVvhMQ)

</div>

---

JobLedger runs your job hunt as a pipeline: agents search and score, you promote and apply. Every role records which source found it, which CV went out, and where the process died — so the next hundred applications produce a diagnosis instead of a feeling.

Everything runs on your own machine: one SQLite file, no account, no server.

### ▶ [Watch the walkthrough](https://youtu.be/JtwXZTVvhMQ)

The whole app in one pass: filling in the profile, registering CVs, writing a search, promoting a lead, recording a rejection, and the analytics that come out of the other end.

[![Home](docs/home.png)](https://youtu.be/JtwXZTVvhMQ)

## How it works

**One record, three stages, a human at every boundary.** A search result becomes an opportunity when *you* promote it, and an application when *you* apply. Agents propose candidates and scores; they cannot advance a role a single stage. That isn't a permission you can grant — the transitions refuse any non-human actor, and no tool exposes them.

**Fit and Want, kept apart.** Two independent Low / Medium / High scores. Fit: can you plausibly do this job. Want: do you actually want it. High-fit/low-want and low-fit/high-want are both real, and both worth knowing before you spend an evening on an application. Each score carries a one-line justification, and the justification is the thing you argue with.

**Rejections require a stage.** No response · after screen · after first interview · after final. A screen failure means the CV is the problem; a post-contact failure means the interview story is. One dropdown, answered permanently — and applications that go quiet get flagged stale after a threshold you set, so "they never answered" becomes a recorded outcome too.

![Analytics](docs/analytics.png)

**Searches run themselves.** Describe what you want and where to look in plain text, then run it manually or on a schedule. A run the app missed while closed queues up and fires on next launch. Deduplication remembers everything you have already seen, at every stage, so each run brings only what is new.

**CVs are first-class.** Register the files you already have. An agent recommends which one fits each opportunity, and the pick is recorded — so "which CV framing got through" becomes a question with an answer.

## Requirements

- Windows 10 or 11
- **One of:** [Claude Code](https://claude.com/claude-code), or [Codex](https://openai.com/codex) from the ChatGPT desktop app — installed, on your `PATH`, and signed in

Runs are billed to whichever account that CLI is signed into. JobLedger never asks for an API key and holds no credentials of its own.

## Install

1. Download `JobLedger-0.1.0-setup.exe` from the [latest release](https://github.com/Forgebotica/JobLedger/releases/latest) and run it.
2. Open the app. The Home screen shows a short setup checklist — profile, a CV, a search, and promoting your first lead — and disappears once you have done all four.

> **The installer isn't code-signed yet**, so Windows SmartScreen will show *"Windows protected your PC"*. Choose **More info → Run anyway**. A signing certificate needs a registered business with trading history, which Forgebotica doesn't have yet. If you would rather check first, scan the installer on [VirusTotal](https://www.virustotal.com/) before running it.

## First run

**Fill in the profile first.** It has two halves — career facts on one side, what you are looking for on the other — and every agent run reads both. Fit is judged against the first half, Want against the second. Scores from an empty profile are worth what you would expect; the screen says so plainly when a half is still blank.

**Then a CV, then a search.** Register the CV files you already have, write a search in plain text, and run it. The first run takes a few minutes and lands its candidates on Home.

**Pick the provider per agent.** Settings → Agents. Each of the three agents chooses its own runtime, model and effort, and each ships pinned to something cheap — the work is reading listings and scoring them, not hard reasoning. A nightly search on a frontier model finds the same jobs and bills like an interactive session.

### Permissions

Every agent's permissions are visible on the Agents screen and checked on every single call, so a change applies to the next call with no restart.

Each agent starts with **its own capability enabled** — the search agent may propose candidates, the enrichment agent may fill in a role, the CV agent may record a recommendation — because an agent denied the one thing it exists for does not do less, it fails halfway through a run you paid for. What it cannot do is anything outside that: no agent can promote, apply or drop, and there is no toggle that would let one.

**External connections are a separate matter, and start wholly denied.** If you point your own Claude Code or Codex session at JobLedger's MCP server, it gets nothing until you say so, key by key.

### System prompts

Every agent's system prompt is yours to edit, down to the CLI command template. The defaults are a starting point, not a constraint.

## Your data

Everything lives in one SQLite file on your machine, at:

```
%APPDATA%\@jobledger\desktop\jobledger.sqlite
```

Registered CVs are copied into a `cvs` folder beside it, and run transcripts into `logs`. No account, no server, no telemetry, no analytics, no crash reports. Back it up by copying the folder.

What *does* leave your machine is what a run needs to do its work: your profile, the search criteria, the roles being reasoned about, and — for a CV recommendation — the contents of the CVs in your library. That goes to Anthropic or to OpenAI depending on which CLI you chose, under that provider's terms, billed to your account there. Forgebotica operates nothing in that path. See [LICENSE](LICENSE.md).

## Known limitations

- **Windows only.** No macOS or Linux build yet.
- **The installer is unsigned** — see the note above.
- **No auto-update.** Watch this repository, or check back here, until there is one.
- **Agents get things wrong.** A salary, a location or a closing date can be misread or invented. Read the listing itself before you apply, and treat the record as a note you made rather than a verified fact.
- **This is v0.1.** I built it for my own job search and released it early.

## Not open source

The source isn't public. This repository exists to distribute the installer, track issues and hold the documentation. See [LICENSE](LICENSE.md).

## Bugs, questions, ideas

Open an [issue](https://github.com/Forgebotica/JobLedger/issues) or email cosmin@forgebotica.com.

If you try it, tell me what breaks.

---

Built by [Cosmin](https://www.linkedin.com/in/cosmin-c/) at [Forgebotica](https://forgebotica.com).
Developed on [StreamKanban](https://streamkanban.forgebotica.com).
