# Claude working methodology — a portable, adversarial discipline for coding with AI

A personal Claude Code working methodology, packaged so it deploys to any machine with one command.
This repo is the **source of truth** for the files that live in `~/.claude` (`%USERPROFILE%\.claude`
on Windows, `$HOME/.claude` elsewhere).

This is one person's working setup, published as the source of truth for their own machines, not a
product. `python sync.py install` replaces the bundled files in your `~/.claude` and backs up what it
replaces. Read [Install and use](#install-and-use) before you run it.

It has **two halves**:

1. **An always-on core.** Six invariants and an OODA loop that hold on every project and every
   machine. The agent asks before building, decides nothing by assumption, documents the *why*, keeps
   docs in sync, proves its work, and writes in plain, active prose.
2. **An opt-in six-step adversarial workflow.** A second AI, the *challenger*, attacks each step
   before it settles. A deterministic script gates progress on a real challenge, and the project's
   docs write themselves as you go.

The only requirement is **Python 3**, already on most machines, with nothing to `pip install`.
Current version **0.5.4**, pre-1.0 on purpose: this is a *living hypothesis*, revised whenever a rule
misfires.

---

## Contents

- [Why this exists](#why-this-exists)
- [What it is, and how it connects](#what-it-is-and-how-it-connects)
- [The always-on core](#the-always-on-core)
- [The docs it creates in your projects](#the-docs-it-creates-in-your-projects)
- [The six-step adversarial workflow](#the-six-step-adversarial-workflow)
- [Install and use](#install-and-use)
- [Honest limits](#honest-limits)
- [Roadmap](#roadmap)
- [Working on the methodology itself](#working-on-the-methodology-itself)

---

## Why this exists

Coding agents fail the same few ways, and so do people in a hurry. They build before they understand
the task. They assume in silence. They leave the *why* behind a change undocumented, let the docs
drift from the code, and skip saying what "done" looks like. Each failure buys a rebuild later.

This methodology is a small, fixed set of rules that heads those off. It deploys into `~/.claude`, so
it holds on every project and every machine. It buys four things:

- **Better agent output.** The agent asks first, decides nothing by assumption, and verifies its own
  work, so there is less rework.
- **A project that explains itself.** Decisions and docs are captured as you go, so the history and
  the *why* survive until someone comes back for them.
- **One standard everywhere.** The same discipline on every repo and every OS, installed with one
  command.
- **A repeatable loop.** Observe → Orient → Decide → Act is a cadence you apply to any work, so
  quality outlives your mood.

The rules are a *living hypothesis*. When one misfires in real use, it gets revised and the reason
gets logged. That is how it improves.

## What it is, and how it connects

**Half 1 — the always-on core (the rules).** `claude/CLAUDE.md` is a lean file that Claude Code loads
into every session. `claude/METHODOLOGY.md` is the full reference, read on demand. Together they
encode an **OODA loop** and six **invariants**: disambiguate first, decide nothing by assumption,
comment to teach, log every decision, keep docs in sync, prove it. This half is *passive*. It shapes
how the agent behaves, and honoring it stays the agent's choice.

**Half 2 — the six-step adversarial workflow (the process that runs the rules).** A task walks six
steps: **Need → Design → Architecture → Implementation → Judgment → Shipping**. At each step a
**builder** (the main AI) proposes. A **challenger** — a separate AI that reads only the written
record and never sees the main conversation — tries to prove the proposal wrong. **You are the
judge**, and nothing advances until you accept it. A deterministic script, `workflow.py`, refuses to
advance a step that never survived a real challenge, and the project's docs write themselves as steps
settle. This half is *active*. It makes the rules fire on real work instead of depending on memory,
and it stays **off** until you turn it on for one task at a time.

**Supporting pieces** travel with the bundle: the `init-project-docs` skill scaffolds a project's
standard docs, the `start-task` skill provides the `/start-task` chat command, an update-check hook
reports a newer published version, a compact status line shows model, effort, context and quota, and
`sync.py` deploys everything and captures live edits back.

### Transport — how the bundle reaches a machine and returns

The repo mirrors the `~/.claude` layout under `claude/`. `sync.py` copies that payload out (`install`)
and pulls live edits back (`capture`), and git carries it between machines. It backs up anything it
replaces, and it resolves paths from its own folder, so you can move or rename the repo.

```mermaid
flowchart LR
  P["claude/ — the payload"] -->|"sync.py install (backs up replaced files)"| L["~/.claude — deployed copies"]
  L -->|"sync.py capture"| P
  P -->|"git commit + push"| H["GitHub"]
  H -->|"sync.py — git pull + install"| L
```

### The workflow loop — how a task moves through the six steps

One thing starts a task: the `/start-task` chat command, a front door over `workflow.py start`, which
writes a `.workflow/marker.json`. For each step the builder drafts, the script bundles the
challenger's context, a challenger subagent attacks it, the script records a *receipt* proving the
challenge happened, you settle, the docs get published, and the step advances against a fresh
receipt. Shipping ends the task with `reset` and a commit.

```mermaid
flowchart TD
  S["/start-task — scaffold docs + begin a task"] --> D["builder drafts the step's draft file"]
  D --> PR["workflow.py prepare — bundles rulebook + COLD + canary + WARM"]
  PR --> C["challenger subagent — attacks cold, then warm; echoes the canary"]
  C --> RE["workflow.py record — verify canary + hash the draft, write the receipt"]
  RE --> J{"human settles — fold the ranked findings"}
  J -->|"revised the draft → receipt goes stale"| PR
  J -->|"a whole clean round"| PU["workflow.py publish — script places the settled prose in the real doc"]
  PU --> A["workflow.py advance — gated on a fresh receipt (--force = recorded override)"]
  A -->|"next step"| D
  A -->|"after Shipping"| RS["workflow.py reset + commit — the hand-off to the next task"]
```

### What makes the loop honest

Three ideas do the load-bearing work.

- **The docs *are* the memory.** Each task is a fresh conversation, and it inherits only what the last
  task *committed*. "Docs write themselves" is therefore structural, not cosmetic: the committed docs
  are the one thing that survives into the next task, and they double as the challenger's unbiased
  reading material.
- **The honest floor: canary and receipt.** `prepare` plants a secret **canary** token near the end of
  the challenger's cold section, and the challenger must echo it back, which proves the bundle was
  read through. `record` verifies the canary, hashes the draft, and writes a **receipt**. `advance`
  refuses a step with no fresh receipt. The limit is stated plainly: the canary proves the bundle was
  *read*, not that a genuinely independent party read it, since the model can read the file too. That
  is an accepted ceiling rather than a hidden claim. `--force` is an override, stamped on the record.
- **The control layer.** A workflow-aware status line shows the current step and its `fresh`, `stale`
  or `missing` receipt state, and a soft nudge tells the model when a challenge is owed. Both *warn*
  and never block. The human keeps the wheel.

The [repository layout](#working-on-the-methodology-itself) names every file in the bundle and the job
it does.

## The always-on core

**Operate as a loop (OODA):** Observe (gather and elicit) → Orient (make sense of it, discard wrong
assumptions) → Decide (choose, since a decision is a hypothesis) → Act (build and test, since an act
is an experiment) → re-Observe. Prefer small, fast cycles.

Six invariants, each firing on a trigger:

1. **Disambiguate first (R1).** Question anything *new* across multiple rounds before building. The
   floor is two rounds, three when the work is also large, each round drilling into the last, stopping
   only when a whole round changes nothing. Unsure whether to ask more or start? Ask more.
2. **Decide nothing by assumption (R2).** Present grounded options with pros, cons and a
   recommendation, then get agreement. Never pick silently.
3. **Comment to teach (D2).** Every block of code says *how* it works and *why* it exists, written for
   a non-expert reader. Never restate the code.
4. **Log every decision (P1).** When a task or plan completes, append a dated entry to `DECISIONS.md`,
   newest first, in the same turn.
5. **Keep docs in sync (P2).** A change that touches a feature, a structure or a direction updates the
   affected docs in the *same* change. Docs never lag code.
6. **Prove it (T2).** State up front how you will know a change worked, as a metric, a threshold or an
   observable signal, and confirm against it before calling it done.

**R3 — ask precisely, explain in prose.** Questions arrive as structured, self-contained options, one
decision each, with zero ambiguity. Prose explains the trade-off around the choices rather than
carrying the ask.

`METHODOLOGY.md` expands these into the full Requirements, Project, Development and Testing set
(R1–R4, P1–P7, D1–D5, T1–T3) with the OODA mapping.

### The 21 writing-style rules

The core's other half governs prose. Twenty-one rules, derived from Strunk and White, cover **every**
natural-language output: replies, docs, code comments, commit messages, README files, in any language.
Every spawned subagent inherits them, so builder and challenger write under the same standard.

- **Sentence mechanics (1–9).** Use the active voice. Put statements in positive form. Prefer definite,
  specific, concrete language. Omit needless words. Write with nouns and verbs rather than adjectives
  and adverbs. Put the emphatic word at the end. Keep related words together. Express parallel ideas in
  parallel form. One idea per sentence.
- **Tone, never sound like a bot (10–18).** No filler openers ("Certainly!", "Great question!"). No
  qualifiers that drain force ("rather", "very", "quite"). No overstatement and no exclamation points on
  ordinary statements. No breezy or falsely chummy manner. No fashionable words ("delve", "leverage",
  "utilize", "robust", "seamless"). Trust the reader instead of over-explaining. Keep unsolicited
  opinion out of informative text. Prefer the plain standard word. Be clear above all.
- **Multilingual (19–21).** The principles hold in every language, Italian included. Match the reader's
  language and never mix two for display. English-specific mechanics, such as that/which and the serial
  comma, apply only when writing English.

**Precedence.** Style serves the work. Where a rule meets a functional or workflow requirement — exact
command syntax, a canary token, a verbatim quote, a required option-block format, or a methodology
invariant — the requirement wins.

They are a steer, not a graded output. The challenger follows them and scores no prose dimension, and
no automated signal measures adherence (risk #33).

## The docs it creates in your projects

Claude keeps a small, **standard set of docs** on a project and *maintains* them as you go. The
`init-project-docs` skill sets them up and **asks a few questions first** rather than dumping files on
you. Every file has exactly one job.

| File | What it's for |
|---|---|
| `README.md` | Orientation and quick start — the front door |
| `CLAUDE.md` | Instructions loaded into every Claude session for the project |
| `docs/OVERVIEW.md` | What you're building, why, the roadmap, and current status |
| `docs/DECISIONS.md` | A dated log of what changed and *why*, newest first |
| `docs/ARCHITECTURE.md` | The components, their boundaries, and the tech stack |
| `docs/CONTRIBUTING.md` | How to change each part safely |
| `docs/RISKS.md` | Things that work now but will bite under scale or deployment |
| `docs/PLAYBOOK.md` | Reusable, cross-project build recipes |

Keep the ones you want and tell Claude to skip the rest.

## The six-step adversarial workflow

The docs write themselves as steps settle, which is what lets the next task start from a blank slate
and still know everything that was decided.

| Step | The question it settles | Writes into |
|---|---|---|
| 1. **Need** | What is actually needed, and what must this explicitly *not* do? | `OVERVIEW` |
| 2. **Design** | Which approach we take, and why the other options lost. | `DECISIONS` |
| 3. **Architecture** | How it's structured inside: the parts and the boundaries between them. | `ARCHITECTURE` |
| 4. **Implementation** | The code, in small blocks, each tested, commented, and red-teamed. | code, tests |
| 5. **Judgment** | Does the finished thing meet the Need from step 1? Go or no-go. | `OVERVIEW` status |
| 6. **Shipping** | What breaks in the real world. Record the risk, harvest the lesson, commit. | `RISKS`, `PLAYBOOK`, release |

### The challenger's nine rules

Every step shares them, and only the target changes.

1. **Point, don't build.** Name what's wrong and leave the fix alone, because writing it costs the
   fresh eyes.
2. **Fair and focused.** Attack the strongest version of the proposal and report only what matters.
3. **Attack anything relevant, and defend a settled decision from the record.** Being *settled*
   protects nothing; being *defensible from the docs* does. Reopening is capped at one round and one
   hop, and the human rules on reopening.
4. **Warn, never block.** A serious flag must be *consciously cleared* by the human.
5. **Rounds until a clean one, and report everything, ranked.** Every finding is tagged blocking,
   material or minor, and only blocking plus material keep the rounds going.
6. **Judge from the written record, reading cold, then warm.** A cold pass covers the proposal and the
   settled docs, and the verdict is fixed *before* the warm pass adds operator context. The challenger
   is only as sharp as the written context it's handed.
7. **Match effort to novelty.** A familiar choice gets a quick fit-check and a genuinely new one gets
   the full multi-round attack. The weight is chosen up front.
8. **Call for an experiment when arguing can't settle it.** A crux about our own thing, such as "is it
   fast enough?", goes to a small throwaway probe, and the result is the deciding vote.
9. **Call for research when nobody knows.** Pull in cited outside context, then vet it like anything
   else.

### The per-step loop

The deployed `workflow.py` drives it.

1. **Draft** the step's work into `.workflow/draft-<step>.md`.
2. **`prepare <step>`** assembles the challenger's bundle (`context.md`): the shared rulebook, then an
   ordered **COLD** section holding your draft and the settled record with a fresh **canary**, then a
   **WARM** section of operator context.
3. **Spawn the `challenger` subagent** at the bundle and nothing else. The rules and the two-pass order
   ride inside the bundle by design.
4. **`record <step>`** verifies the canary echo, confirms the draft is unchanged since `prepare`,
   hashes it, and writes the receipt. It fails closed, with no partial green.
5. **Settle with the human.** Bring the ranked findings and decide together. Revising the draft flips
   its receipt **stale** and blocks `advance` until you re-`prepare`, re-challenge and re-`record`,
   which is the multi-round loop working. Fold accepted corrections into the **draft**, not only into
   the published entry.
6. **`publish <step>`** places your settled prose between the doc's sentinels, and the script does it
   rather than you. Log steps (Need, Design, Judgment) accumulate a dated entry, Architecture writes
   one section per component, and Shipping has no auto-doc, leaving `RISKS`, `PLAYBOOK`, `CHANGELOG`
   and the commit hand-written.
7. **`advance`** moves to the next step against a fresh receipt. `advance --force` is a conscious,
   recorded override.

### Turning it on and off

`/start-task "<goal>"` opens a task, and `python workflow.py reset` ends it by removing the marker. No
marker means no workflow, so quick fixes and throwaway scripts stay untouched. Turn on the ambient
status-line indicator and nudge for a machine with `python sync.py enable-workflow`.

## Install and use

**Set it up, and keep it current, with one command.** Get this folder onto the machine with `git clone
<your-repo-url>`, or copy it through any channel such as OneDrive, Google Drive or a USB stick. Then,
from inside the folder:

```
python sync.py
```

That's the everyday command. With **no subcommand** it brings `~/.claude` up to date: on a git clone
it pulls the latest and installs it, and on a plain copy it installs what's here. It backs up anything
it replaces as `*.<timestamp>.bak`. **Restart Claude Code** afterwards and check that `/skills` lists
`init-project-docs`. Run it again any time to update, and use `python3` on macOS and Linux.

One thing to know before the first run: `install` **replaces** `~/.claude/CLAUDE.md` wholesale instead
of merging it. Keep any personal instructions there committed here too, or ask Claude to split the
core into its own imported file.

**The full command set:**

| Command | What it does |
|---|---|
| `python sync.py` | **The everyday one** — update (git clone) or install (plain copy) |
| `python sync.py update` | The explicit form: `git pull --ff-only`, then install |
| `python sync.py install` | Deploy the files here into `~/.claude` (no pull; backs up replaced files) |
| `python sync.py capture` | The reverse direction — copy live `~/.claude` edits back into the repo, then commit |
| `python sync.py status` | Read-only readout of where you stand across GitHub ↔ repo ↔ live `~/.claude` |
| `python sync.py check` | Ask whether a newer version is published |
| `python sync.py enable-hook` · `disable-hook` | Turn the in-session update notice on or off |
| `python sync.py enable-statusline` · `disable-statusline` | Show or hide the status line |
| `python sync.py enable-workflow` · `disable-workflow` | Turn the six-step control layer on or off (add `nudge`, `statusline` or `all`; `all` is the default) |

**Driving a workflow task.** Start one from Claude's chat with **`/start-task "<goal>"`**. It scaffolds
any missing docs, runs the bootstrap in Claude's own shell, and opens the Need step, so you never type
the path. Under the hood it drives the deployed engine at `python "$HOME/.claude/workflow/workflow.py"`,
or `%USERPROFILE%\.claude\workflow\workflow.py` on Windows, whose verbs are:

| Command | What it does |
|---|---|
| `workflow.py start "<task>"` | Begin a task — writes `.workflow/marker.json` |
| `workflow.py status` | Print the current task, step, and each step's receipt state |
| `workflow.py prepare <step>` | Assemble the challenger's bundle and plant a fresh canary |
| `workflow.py record <step>` | Verify the challenge (canary + draft hash) and write the receipt |
| `workflow.py publish <step>` | Place the settled prose into its real doc |
| `workflow.py advance [--force]` | Move to the next step (gated on a fresh receipt; `--force` records an override) |
| `workflow.py reset` | Clear the task state, ending the task |

**Get told when there's an update (optional, set once).** `python sync.py enable-hook` adds a
`SessionStart` hook, so a newer version shows a short "what changed" notice at most once a day. It
uses a fast timeout, stays silent when you're up to date or offline, and never blocks. Turn it off
with `disable-hook` or `METHODOLOGY_UPDATE_CHECK=0`.

**The status line (optional, set once).** `python sync.py enable-statusline` puts a compact,
dependency-free line under your prompt:

```
mdl:opus-4.8 eff:max ctx:8% 15.5k/200k 5h:34% @16:21
```

`mdl` is the active model, `eff` the reasoning effort, `ctx` the context used as a percentage plus
tokens against the window, and `5h` the rolling five-hour quota used with its reset time. Restart
Claude Code to see it.

## Honest limits

This project's ethos is candor, so the limits sit here rather than buried. Each entry works now, at
single-user scale, and would bite under deployment, sharing or concurrency. **The headline caveats, if
you read nothing else:**

- **It's model-dependent (#9).** The deterministic parts are proven, but *whether the model spawns the
  challenger* stays probabilistic at roughly 70–80%. The design makes a miss visible and cannot force
  the act.
- **The honest floor has a ceiling (#18).** The canary proves a bundle was read, not that a truly
  independent party read it. Stated, not hidden.
- **The challenger's cold discipline is reassured, not proven (#27, #30).** Version 0.5.0 corrected the
  text that overclaimed it, and a controlled experiment reassures, but a "pass" of a fail-only probe
  cannot positively prove the behavior. Consciously accepted.
- **It's single-user by assumption.** Concurrency, sharing and multi-writer safety (#11, #23, #26) are
  accepted trade-offs for one person's `~/.claude`, and they are the first things a sharing milestone
  revisits.
- **It's pre-1.0**, a living hypothesis, deliberately.

The register below lists the **26 entries that remain open, accepted or deferred**. Seven further
entries are closed and live in `docs/RISKS.md`, which holds the full detail for all 33: what each one
is, why it bites, and what to do about it. "Accepted" means a conscious, recorded decision to live
with it.

| # | Risk | Severity | Status |
|---|---|---|---|
| 3 | Live `~/.claude` edits diverge from the repo when you forget to `capture` | High in theory / Low in practice | Mitigated — the repo-only flow never overwrites; `sync.py status` reports drift |
| 4 | `install` replaces the whole `~/.claude/CLAUDE.md` instead of merging it | Medium | Documented — it backs up first |
| 5 | The root `CLAUDE.md` is gitignored, so it never syncs across machines | Low | Accepted by design |
| 6 | The transport requires Python 3 | Low | Accepted — standard library only, and Python is everywhere here |
| 9 | **Whether the model spawns the challenger is probabilistic (~70–80%)** | Medium | Accepted and mitigated — a miss is made *visible*, never prevented |
| 10 | `publish` homogenizes a mixed-newline doc to its dominant ending | Low | Accepted — `.gitattributes` pins docs to LF |
| 11 | `publish` has no compare-and-swap, so a concurrent edit in the read→write window is lost | Low | Open but inert — the hooks are read-only and never write |
| 13 | `publish` certifies the challenged *draft*, not the *entry* it writes | Low | Mitigated — `record` clears stale entries, and a human reviews each entry |
| 14 | `--update` to a wrong-but-existing section slug replaces the wrong section | Low | Accepted — the operator reads the diff before committing |
| 15 | **Later steps challenge a record lacking every earlier correction** (`prior_settled` feeds *drafts*) | Medium | Open — deferred to the "record's identity" milestone; it *bit live* |
| 18 | **The canary proves the bundle was *read*, not *fresh*** | Medium | Copy-drift half closed by the rooting fix; the general half is deferred as #32 |
| 19 | **`install` hot-swaps the live machinery under a running task** | Medium | Accepted — structural in this repo; `sync.py status` and the pin discipline mitigate |
| 20 | The marker and git walk-up have no HOME or depth bound | Low | Accepted — harmless for self-contained repos |
| 21 | `_write_settings` is non-atomic, and its `.bak` names are second-granular | Low | Accepted — recover from an earlier `.bak` or from git |
| 22 | Nothing self-heals `.workflow/.gitignore` if it is removed mid-task | Low | Accepted — visible in `git status`, and `start` re-creates it |
| 23 | Concurrent same-repo sessions can lose a nudge-state update, costing one duplicate nudge | Low | Accepted and self-healing — the next turn re-quiets |
| 24 | The deployed hooks don't advertise their own off-switch | Low | Accepted — a discoverability gap, re-deferred |
| 25 | **Interior churn ships silently** — a scratch file inside a named directory ships on the next `install` | Low | Accepted — *visible* in install's output; guard it with a walk-faithful pre-flight |
| 26 | **A gitignored file inside a named directory ships**, because the walk skips `.gitignore` | Low for personal use | Accepted — the first thing a sharing milestone must revisit |
| 27 | **The challenger's cold-standard instruction is reassured, not proven** | Medium | Accepted — the thinnest proof corner; a fail-only probe cannot confirm it |
| 28 | The honest block's standard depends on runtime injection, so it varies across runtimes | Low | Accepted — varying but honest beats fixed and false |
| 29 | Over-claim review is bounded and single-party | Low | Accepted — no complete automated guard exists for the class |
| 30 | **The honest text's only live check is post-deploy and covers one repo** | Medium | Accepted — no pre-ship close is possible |
| 31 | The wrong-copy warning is deferred | Low | Deferred — the proposed mechanism was defective |
| 32 | Warm-source drift detection is deferred | Low | Deferred — it would fire on the common edit path |
| 33 | **The 21 writing-style rules are an unmeasured steer**, and methodology dilution is watched rather than detected | Low–Medium | Accepted — the operator watches adherence and revises a rule that misfires |

## Roadmap

**Shipped and deployed (0.5.4):** the always-on core with the 21 writing-style rules, the
cross-platform `sync.py`, the `init-project-docs` and `start-task` skills, the update hook, the status
line, and the full six-step workflow, live in `~/.claude` and firing on its own. The path there:

- **0.4.0** shipped the workflow and taught the installer to deploy whole directories instead of a
  hand-maintained file list.
- **0.5.0** made the challenge harness honest about itself. It stopped telling the challenger that it
  "knows only the bundle" or that a cold read is forced. The release settled over a four-round
  Judgment in which the harness caught its own verdict overclaiming its evidence, which is exactly the
  defect the release removes.
- **0.5.1** added the `/start-task` chat command and taught `init-project-docs` to scaffold
  workflow-ready docs.
- **0.5.2** added the 21 writing-style rules to the always-on core.
- **0.5.3** audited every shipped and tracked doc against the code and reconciled the two.
- **0.5.4** made the challenger attack at the operator's own strength, inheriting the session's model
  and effort, and forbade the spawn-time override that could quietly hand the attack to a weaker
  reader than the one proposing.

**Next themes**, each an opt-in milestone, none started:

- **The record's identity** (risk #15) is the strongest candidate, because it holds the only *measured*
  harm in the theme. `prior_settled` hands a later challenger a draft labelled "settled record", so a
  cold reader cannot tell a *superseded* draft from the current one. It needs a block-reader the engine
  lacks, plus a per-section shape.
- **The deploy and control layer** covers off-switch discoverability (risk #24), wiring the built-in
  reviewers into Implementation's attacker team, and an install-side guard in `sync.py`.
- **Sharing** revisits the gitignored file that ships from inside a named directory (risk #26) before
  the bundle reaches anyone else, where the blast radius grows.

## Working on the methodology itself

**Mental model.** *Content* lives in `claude/`: the methodology, skills, agents, hooks and the workflow
machinery. *Transport* lives at the root, in `sync.py`. **The repo is the source of truth**, and
`~/.claude` holds deployed copies. Use `python` on Windows and `python3` on macOS and Linux.

**Repository layout:**

```
claude/                     # THE PAYLOAD — exactly what ships into ~/.claude
  CLAUDE.md                 #   always-on core (six invariants + OODA), loaded every session
  METHODOLOGY.md            #   full rule reference, read on demand
  VERSION                   #   machine-readable current version (single source of truth)
  CHANGELOG.md              #   per-release history (also what the update check reads)
  statusline.py             #   compact status line (model · effort · context · quota)
  statusline_wf.py          #   workflow-aware step/receipt segment
  skills/init-project-docs/ #   scaffolds a project's standard docs
  skills/start-task/        #   the /start-task chat command (the workflow bootstrap)
  agents/challenger.md      #   the adversarial challenger subagent
  hooks/                    #   check_version.py (update notice)
  workflow/                 #   workflow.py (engine), rulebook.md (challenger rules),
                            #   conductor.md (loop), nudge.py (challenge-owed nudge)
sync.py                     # THE TRANSPORT — one cross-platform, stdlib-only deploy/capture script
docs/                       # this repo's own project docs (tracked in git; NOT shipped)
  OVERVIEW.md · DECISIONS.md · ARCHITECTURE.md · CONTRIBUTING.md · RISKS.md · PLAYBOOK.md · WORKFLOW.md · OPERATOR.md
tests/workflow/             # standalone test scripts (run each directly, not under pytest)
CLAUDE.md                   # local repo-navigation notes (gitignored; not part of the payload)
```

Keep two things distinct. **`claude/` is the payload**, so editing it changes what deploys. **The root
`CLAUDE.md` and `docs/` are local navigation aids** for working on the repo, and they never ship.

**The edit, run, see-it loop.** Pick the direction that matches where you edited.

- **Edited the repo (`claude/…`)?** Run `python sync.py install`, restart Claude Code, then verify:
  `/skills` lists `init-project-docs`, and the core rules are in effect.
- **Edited the live files in `~/.claude` during a session?** Run `python sync.py capture` first to pull
  them back, then `git add -A && git commit && git push`. Committing without capturing lets the repo
  and the live files drift.
- **On another machine?** Run `git pull`, then `python sync.py install`.

**Common changes:**

- **Tweak a rule.** Edit `claude/CLAUDE.md` for the core or `claude/METHODOLOGY.md` for the full
  reference, then install, restart and confirm.
- **Change doc scaffolding.** Edit `claude/skills/init-project-docs/SKILL.md`, reinstall, then re-run
  the skill in a scratch repo.
- **Add a file to the bundle.** Drop it inside a named directory (`skills/`, `agents/`, `hooks/`,
  `workflow/`) and it ships automatically, with no code edit. A *new top-level* file or directory under
  `claude/` must be named in `sync.py`'s `BUNDLE_ROOT_FILES` or `BUNDLE_DIRS`, or added to `IGNORE`.
  Otherwise `install` **halts** until you classify it, which is fail-closed by design.
- **Change install or sync behavior.** Edit `sync.py`, keeping it location-independent
  (`Path(__file__).parent`), non-destructive (back up before overwriting) and standard-library only.
  Test it against a throwaway `HOME` or `USERPROFILE` first.
- **Bump the version.** Edit `claude/VERSION`, the anchor, and keep the `CLAUDE.md` and
  `METHODOLOGY.md` headers plus the top `CHANGELOG.md` heading in step. A cross-file consistency test
  (`tests/workflow/test_sync_bundle.py`) fails the suite if any site drifts.

**Tests.** The `tests/workflow/*.py` files are **standalone scripts**. Run each directly, as in `python
tests/workflow/test_workflow.py`, rather than under pytest. Each prints `N/N checks passed` and exits
non-zero on failure. They deploy the bundle into a throwaway temp directory, so they test the *copied*
shape and never touch your live `~/.claude`.

**Dogfooding.** This repo builds itself by its own rules. Every milestone runs through the six-step
workflow with a real challenger attacking each step. The durable history and the *why* live in
`docs/DECISIONS.md`, and the reusable recipes in `docs/PLAYBOOK.md`.

**The doc map** (tracked in git, never shipped): `OVERVIEW` holds what, why and status. `DECISIONS` is
the dated log. `ARCHITECTURE` covers components and contracts. `CONTRIBUTING` explains how to change
each part. `RISKS` is the full register. `PLAYBOOK` collects reusable recipes. `WORKFLOW` documents the
six-step design. `OPERATOR` records how the developer actually works, and serves as a warm source for
the challenger.

**Two last notes.** On Windows, if `python` prints a Microsoft Store message or seems to do nothing,
Python isn't installed and you're hitting the Store alias stub. Install Python 3 from
[python.org](https://www.python.org/downloads/), ticking *"Add python.exe to PATH"*, verify with
`python --version`, and run again. The Mermaid diagrams above render on GitHub and in most Markdown
viewers; a plain terminal shows them as fenced code, and the surrounding prose covers the same ground.
