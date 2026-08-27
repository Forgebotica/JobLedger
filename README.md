<div align="center">

<img src="docs/logo.png" width="120" alt="JobLedger">

# JobLedger

**The job search, with a record.**

[Download for Windows](https://github.com/Forgebotica/JobLedger/releases/latest) ·
[jobledger.forgebotica.com](https://jobledger.forgebotica.com) ·
[Demo video](https://youtu.be/JtwXZTVvhMQ)

</div>

---

JobLedger runs your job hunt as a pipeline. Agents search and score, you promote and apply. Every role keeps a record of which source found it, which CV went out, and where the process stopped, so that after a hundred applications you can see what is actually working.

Everything runs on your own machine: one SQLite file, no account, no server.

### ▶ [Watch the walkthrough](https://youtu.be/JtwXZTVvhMQ)

The whole app in one pass: filling in the profile, registering CVs, writing a search, promoting a lead, recording a rejection, and the analytics that come out of the other end.

[![Home](docs/home.png)](https://youtu.be/JtwXZTVvhMQ)

## How it works

**One record, three stages.** A search result becomes an opportunity when *you* promote it, and an application when *you* apply. Agents propose candidates and scores. They cannot move a role between stages, and there is no permission that would let them: the transitions refuse any non-human actor, and no tool exposes them.

**Fit and Want are scored separately.** Two independent Low / Medium / High scores. Fit: can you plausibly do this job. Want: do you actually want it. A role can score high on one and low on the other, and both cases are worth seeing before you spend an evening on an application. Each score comes with a one-line justification, and you can edit either score.

**Rejections record a stage.** No response, after screen, after first interview, or after final. A rejection at screening points at the CV. A rejection after contact points at the interview story. It is one dropdown, answered once. Applications that go quiet are flagged stale after a threshold you set, so "they never answered" ends up in the record too.

![Analytics](docs/analytics.png)

**Searches run themselves.** Describe what you want and where to look in plain text, then run it manually or on a schedule. A run the app missed while it was closed is queued and fires on the next launch. Deduplication covers every stage, so each run only brings what you have not already seen.

**CVs are first class.** Register the files you already have. An agent recommends one per opportunity and the choice is recorded, so you can later answer which CV framing got through.

## Requirements

- Windows 10 or 11
- **One of:** [Claude Code](https://claude.com/claude-code), or [Codex](https://openai.com/codex) from the ChatGPT desktop app. Installed, on your `PATH`, and signed in.

Runs are billed to whichever account that CLI is signed into. JobLedger never asks for an API key and holds no credentials of its own.

## Install

1. Download `JobLedger-0.1.0-setup.exe` from the [latest release](https://github.com/Forgebotica/JobLedger/releases/latest) and run it.
2. Open the app. The Home screen shows a setup checklist (profile, a CV, a search, your first promotion) and disappears once all four are done.

> **The installer isn't code-signed yet**, so Windows SmartScreen will show *"Windows protected your PC"*. Choose **More info → Run anyway**. A signing certificate needs a registered business with trading history, which Forgebotica does not have yet. If you want to check first, scan the installer on [VirusTotal](https://www.virustotal.com/) before running it.

## First run

**Fill in the profile first.** It has two halves: career facts on one side, what you are looking for on the other. Every agent run reads both. Fit is judged against the first half and Want against the second. Scores from an empty profile are worth very little, and the screen tells you when a half is still blank.

**Then a CV, then a search.** Register the CV files you already have, write a search in plain text, and run it. The first run takes a few minutes and lands its candidates on Home.

**Pick the provider per agent.** Settings → Agents. Each of the three agents has its own runtime, model and effort setting, and each ships pinned to something cheap. The work is reading listings and scoring them, so a nightly search on a frontier model finds the same jobs and costs a great deal more.

### Permissions

Every agent's permissions are visible on the Agents screen and checked on every call, so a change applies to that agent's next call with no restart.

Each agent starts with its own capability enabled. The search agent may propose candidates, the enrichment agent may fill in a role, the CV agent may record a recommendation. An agent that cannot do the one thing it exists for still spawns, still reads everything it needs, and then fails at the last step of a run you paid for. Nothing beyond that capability is available: no agent can promote, apply or drop, and no toggle exists that would allow it.

**External connections start with everything denied.** If you point your own Claude Code or Codex session at JobLedger's MCP server, it gets nothing until you enable each key yourself.

### System prompts

Every agent's system prompt is yours to edit, down to the CLI command template. The defaults are a starting point and all of them can be changed.

## Your data

Everything lives in one SQLite file on your machine, at:

```
%APPDATA%\@jobledger\desktop\jobledger.sqlite
```

Registered CVs are copied into a `cvs` folder beside it, and run transcripts into `logs`. No account, no server, no telemetry, no analytics, no crash reports. Back it up by copying the folder.

A run does send some of that out. It sends your profile, the criteria of the search being run, the roles it is reasoning about, and for a CV recommendation the contents of the CVs in your library. That goes to Anthropic or to OpenAI depending on which CLI you chose, under that provider's terms, billed to your account there. Forgebotica operates nothing in that path. See [LICENSE](LICENSE.md).

## Known limitations

- **Windows only.** No macOS or Linux build yet.
- **The installer is unsigned.** See the note above.
- **No auto-update.** Watch this repository until there is one.
- **Agents get things wrong.** A salary, a location or a closing date can be misread or invented. Read the listing itself before you apply, and treat what is in the record as a note you made.
- **This is v0.1.** I built it for my own job search and released it early.

## Not open source

The source isn't public. This repository exists to distribute the installer, track issues and hold the documentation. See [LICENSE](LICENSE.md).

## Bugs, questions, ideas

Open an [issue](https://github.com/Forgebotica/JobLedger/issues) or email cosmin@forgebotica.com.

---

Built by [Cosmin](https://www.linkedin.com/in/cosmin-nicolae123) at [Forgebotica](https://forgebotica.com).
Developed on [StreamKanban](https://streamkanban.forgebotica.com).
