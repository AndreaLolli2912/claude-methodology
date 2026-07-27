# Overview

> What we're building, why, the roadmap, and current status. Living document — update
> whenever direction or status changes.

## What it is
`claude-methodology` is the **source of truth** for a personal Claude Code working
methodology and the files that live in `~/.claude` (`%USERPROFILE%\.claude` on Windows,
`$HOME/.claude` elsewhere). It packages the always-on core (`claude/CLAUDE.md`), the full
rule reference (`claude/METHODOLOGY.md`), the `init-project-docs` and `start-task` skills, the
six-step adversarial workflow machinery (`claude/workflow/` + the `challenger` agent), the
update-check hook, and two status lines (`claude/statusline.py` and the workflow-aware
`claude/statusline_wf.py`) — plus a single cross-platform script, `sync.py`, that deploys
them onto a machine (`install`) and captures live edits back into the repo (`capture`). The
goal: reproduce the exact same Claude working style on any machine with one command, and keep
every machine in sync through git.

## Why (constraints)
- **Single-user, personal tooling.** Not a product; optimized for one person's workflow.
- **Cross-platform, Python-only.** Runs on Windows/macOS/Linux; the sole requirement is
  Python 3 (no installs, standard library only). `~/.claude` means `%USERPROFILE%\.claude`
  on Windows, `$HOME/.claude` elsewhere.
- **Repo is authoritative.** The live `~/.claude` files are deployed copies; edits round-trip
  back through `sync.py capture` before committing. Never let the two silently diverge.
- **Location-independent.** `sync.py` resolves paths from its own folder, so the repo can be
  moved or renamed without breaking.
- **Non-destructive install.** `sync.py install` backs up anything it overwrites as `*.<stamp>.bak`.

## Roadmap
| Stage | What | Status |
|------:|------|--------|
| 1 | Windows bundle: core + methodology + `init-project-docs` skill, install/capture scripts | Done (v0.1) |
| 2 | Git-based sync as the primary multi-machine flow (clone → pull → install; capture → commit → push) | In use; may automate |
| 3 | Cross-platform support — one `sync.py` runs install & capture on Windows/macOS/Linux | Done |
| 4 | Grow the bundle (more skills/agents) as the methodology matures | In progress (bundle ships `agents/`, `hooks/`, `workflow/` alongside `skills/` since v0.4.0) |
| 5 | Active adversarial workflow (six steps + a challenger) that makes the rules *run* | **Done (deployed v0.4.0, hardened v0.5.0)** — **M1–M7 complete**: the workflow is built, deployed, and **fires on its own** (workflow-aware status line + nudge + the D-2 rooting fix, live in `~/.claude`); M6 shipped the directory-whitelist transport; **M7 (harness honesty) shipped 2026-07-21** — the challenger-facing text stops overclaiming (the honest text is now live in `~/.claude`), `global_habits` retired, `context_hash` removed, settled over a **4-round Judgment that caught its *own* verdict overclaiming its evidence** (see DECISIONS). The build plan in `docs/WORKFLOW.md` is closed; open refinements are RISKS #15/#18 and a prospective M8 |

## Current status

<!-- WF:anchor:current-status -->

<!-- WF:judgment:83bec886:start -->
**Repo-wide documentation clean-up · Judgment settled — GO (2026-07-27, task `83bec886`).** The three-job
proof bar the Need set is met; the terminal review the Need promised ran to convergence; the operator ruled
GO. This entry is the durable home for the audit's figures — `reset` deletes `.workflow/`, so the inventory,
register and run-on totals live here and in the six dated DECISIONS entries (2026-07-23).

**The verdict against the Need's three jobs.**
- **Job 1 (version drift) — met.** Suite **45/47 → 47/47** at `d6d28a3`; held green through every commit;
  the full twelve-suite set is **275/275**. The gate bit once on the record — a `$HOME` fix briefly split
  the `workflow.py start` literal check 12a asserts (47→46), caught pre-commit and restored — evidence the
  floor is live.
- **Job 2 (evergreen style) — met in its ruled form; original density scope consciously descoped.** The
  pilot proved the operator's em-dash-dense voice is house style (zero discretionary style edits on a
  representative doc), so the operator ruled the pass **framing-only**. Banned words: **zero introduced**
  across all measured files. Run-on totals moved 428 → 439, **every delta added ruled-row prose in each
  doc's own idiom** — no pre-existing sentence restyled (proven two ways: the ledger accounts for every
  hunk, and `git diff` == `git diff -w` shows none is pure reflow). The Design reserved `ARCHITECTURE.md`
  and `RISKS.md` for their own density checkpoint; it **did not run** — the operator consciously accepts the
  two densest docs unexamined for density, on the voice-wins evidence and the minimal-diff constraint.
- **Job 3 (framings) — met.** **45 ruled framing rows** across the 18-file set, each *old → verified
  reality → new claim* with a **quoted-snippet** citation (never a line number — proven necessary when a
  RISKS citation to `sync.py:404` pointed at a verb that had moved to `:677`). Every judgment-bearing row
  operator-ruled; every mechanical row a default-accept batch. Checked three ways: the operator throughout;
  the terminal challenger; and a per-row citation floor (the ~15 code-cited rows re-resolved against live
  code, the ~25 cross-doc rows backstopped by the consistency register + the DECISIONS entries).

**The terminal review — the Need's second challenger event.** An independent challenger attacked the whole
diff over successive recorded rounds. It earned its keep: rounds 2–3 caught two **real dropped
deliverables** — the scheduled `judgement`→`judgment` CANON sweep (`df34ad0`, three-site lockstep) and the
lone evergreen survivor at `RISKS.md:323` (`dd6cb90`); a certification round caught a **stale embedded
diffstat** in the Judgment artifact (fixed). The later rounds found no new repo defect and verified the
factual spine sound. Honest limit, recorded not hidden: no round tables its own findings, so a
self-certified "clean round" is not reachable by construction; the operator cleared this consciously rather
than loop indefinitely, the substance having been verified across rounds. The GO is the operator's ruling
under rule 4, not a builder self-declaration.

**Two conscious clearings at the gate.** (1) The task's **single normative edit** — realigning
`METHODOLOGY.md`'s round rule to the shipped rulebook (material findings keep rounds going) — cleared as an
in-scope Job-3 framing fix, since it reconciled the doc with the rulebook, `challenger.md`, its own per-step
loop, and every recorded task, against an M6 line never DECISIONS-ruled. (2) The `ARCHITECTURE`/`RISKS`
density checkpoint, accepted unexamined (above).

**Two honest ceilings.** (a) Discovery completeness is best-effort and **demonstrated-imperfect** — three
misses surfaced this task (the M3 marker; the CANON sweep; the RISKS evergreen instance), each caught by a
backstop (an audit wave; the terminal review) and fixed; the unquantified residual is a miss no backstop
catches, worst in the six docs that took the lighter framing-only pass. (b) The one behavioral edit to the
core is operator-ruled, not measured.

**Durable figures.**
- *Consistency register — clean on every shared count:* 21 writing-style rules · 6 core invariants ·
  9 challenger rules · 4 bundle directories · 6 workflow steps · 14 shipped bundle files. Agree across every
  site; WORKFLOW's stale three-directory claim (fixed in the pilot) was the only disagreement found.
- *Frozen-literal inventory:* `OVERVIEW`, `ARCHITECTURE` and `DECISIONS` carry the machine-asserted anchors
  and the M7 `CANON` lockstep (`rulebook.md` + `challenger.md` + `test_workflow.py`, normalized-equal);
  README, WORKFLOW, CONTRIBUTING, PLAYBOOK and RISKS carry **zero** code references.
- *Run-on totals:* 428 → 439, the +11 entirely added ruled-row prose (ARCHITECTURE +7 banner/past-tensing,
  RISKS +3 dated closes, WORKFLOW +1 status block).
- *Branch diff:* 13 files, 461 insertions / 113 deletions; `git diff` == `git diff -w` on every file (zero
  pure reflow).

**Commits (branch `docs-cleanup`, off the green `main`):** `fa5f844` (WORKFLOW pilot) · `a3e862c`
(ARCHITECTURE) · `3a8d95c` (OVERVIEW) · `2c4d16b` (RISKS) · `6566e12` (README/PLAYBOOK/CONTRIBUTING) ·
`d7596e3` (payload) · `df34ad0` + `dd6cb90` (terminal-review fixes). Job 1 and the step records are on
`main` (`d6d28a3`, `c3ed10a`).

**Still owed at Shipping (Step 6):** the `0.5.3` version decision (operator's call), the `install` + live
observation, `workflow.py reset`, and the hand-written CHANGELOG / commit / PR. `0.5.3` lands *after* this
Judgment and re-runs the literal checks + suite — it cannot inherit this green.
<!-- WF:judgment:83bec886:end -->

<!-- WF:need:83bec886:start -->
**Repo-wide documentation clean-up · Need settled (2026-07-22, task `83bec886`).** Settled over ten
challenge rounds; the operator ruled each open call. Run as the workflow's own dogfood — the
methodology repo cleaning its own docs under the six-step workflow.

**The need — three distinct jobs, one pass.** (1) Fix the factual version drift that reddens the
suite; (2) clean the evergreen prose to the project's own 21 writing-style rules; (3) correct
incorrect framings — reconcile a doc's claim with verified behavior. The trigger: the repo should
obey the 21 rules it shipped on 2026-07-21.

**Scope — 18 Markdown files in five tiers, plus 2 test files** (all 17 tracked `.md` + the root
`CLAUDE.md`, cross-checked against `git ls-files`):
- *Evergreen, full copyedit:* README, ARCHITECTURE, CONTRIBUTING, PLAYBOOK, RISKS, WORKFLOW,
  OVERVIEW (top sections), root `CLAUDE.md`.
- *Operator-ruled (behavioral):* `claude/CLAUDE.md`, `METHODOLOGY.md`, `OPERATOR.md`.
- *M7 lockstep:* `rulebook.md` + `challenger.md` + the test's `CANON` literal.
- *History, fact-only:* `DECISIONS`, `CHANGELOG` bullets, OVERVIEW's "Current status".
- *Trigger/steer, frozen:* the two `SKILL.md` files, `conductor.md`.
- *Surgical code:* `test_sync_bundle.py` (14a's anchor bumped `0.5.1`→`0.5.2` — its documented
  per-release tripwire, updated not de-armed) and `test_workflow.py`'s `CANON`.

**Settled constraints.** A style edit changes surface only, never a rule's normative meaning. History
is preserved — fix a fact, never restyle. Trigger/steer text and verbatim quotes stay frozen. Minimal
diff — no gratuitous line-rewrap, so the review shows only real changes. The repo↔live boundary is
frozen both ways (no `install`, no `capture`) until the task closes, binding the agent as well as the
operator.

**How it runs.** Two commits — the version/test fix first, returning main to green; the doc pass
second. Two challenger events — per step, then a final pass over the whole diff. I discover
inconsistencies and framings systematically; the operator rules every framing and factual change; I
direct-apply only non-normative evergreen prose.

**Proof (T2) — a signal per job.** Job 1: the suite goes red → green and stays green. Job 2: per-doc
before/after counts of banned words (target zero, each exception justified) and a run-on proxy — an
objective floor over roughly 2–3 of the 21 rules, the rest judgment. Job 3: each framing recorded as
old claim → verified reality (cited to code) → new claim, checked by the operator and the final
challenger. Across all: zero unintended literal churn, cross-copy rule wording aligned, cross-references
resolve. **Honest ceiling:** discovery completeness and behavioral edits to the core are best-effort
and visible, not proven.
<!-- WF:need:83bec886:end -->

<!-- WF:need:c9887ef5:start -->
**Writing-style rules in the always-on core · Need settled (2026-07-21, task `c9887ef5`).**
Ran through the workflow over three challenge rounds; the operator settled each call.

**The need.** The methodology steers *how work runs* but carried no general writing-style layer
(only D2 for comments, R3 for questions). The operator wanted one durable style — clear, plain,
active, non-robotic — applied every session and every project, "without forgetting the rest of the
workflow."

**Settled.**
- **A 21-rule block ships in `claude/CLAUDE.md`** (Strunk & White-derived: active voice, positive
  form, concrete language, omit needless words, no filler openers, no fashionable words; multilingual,
  English + Italian). It loads every session and is injected into every spawned subagent, so builder
  and challenger both write under it.
- **A one-line precedence guard** keeps style subordinate to the work: exact syntax, a canary token, a
  verbatim quote, a required option-block, or any methodology invariant outranks a style rule.
- **Verbatim = install-exactly, revisable later.** The block enters byte-for-byte; it stays revisable
  like any rule, so the living-hypothesis safety net stays real.
- **Core only — the full Strunk & White extraction was NOT shipped.** A reference layer in
  `METHODOLOGY.md` was built, then dropped: no reader triggers it, and it concentrates copyright
  exposure. The operative 21 rules meet the goal alone.
- **Scope A (steer, not graded):** the challenger follows the rules but gains no prose-grading
  dimension; Option B (enforcement) stays available if the steer proves weak.

**Honest bar (T2).** Proven: the block + guard install, deploy, and inherit; a subagent probe confirms
exact tokens survive the rules; a sample paragraph obeys them. NOT claimed: that prose objectively
"got better" — that benefit is an accepted, unmeasured steer, watched by the operator over time, not
auto-detected. The core grows ~24 lines, accepted as the operator's chosen load. Version 0.5.1 → 0.5.2.
<!-- WF:need:c9887ef5:end -->

<!-- WF:need:b86710c6:start -->
**M7 — The harness stops overclaiming · Need settled (2026-07-17, task `b86710c6`).**
Dogfooded in-repo through the live workflow; converged over **seven** adversarial challenge
rounds. The count was earned, not churn: the milestone *shrank* as it went — a bundle split was
explored across four rounds and dropped, and `#15` was carved out to M8 — rather than reversing
settled calls. The scope test each round was T2 (prove it) and the whitelist-shape rule
(*a claim that keeps needing one more exception is the wrong shape*).

**The need — the harness tells a challenger things that are not true, and stays silent about one
thing that is.**
1. *It claims the challenger knows only the bundle.* Four shipped texts say so — the rulebook
   (*"you inherit no chat memory: the bundle is all you get"*), `challenger.md:8`
   (*"the context bundle... is the ONLY thing you know"*), `OPERATOR.md`'s Scope, and
   `cmd_prepare`'s docstring (*"forcing is deferred to M4"*, a milestone shipped twice ago). All
   false: a spawned subagent receives the global + project `CLAUDE.md` and this project's
   auto-memory index **before it reads a byte**, and that index carries operator-habit lines that
   are warm content by the harness's own definition. Sixteen consecutive challengers reported
   holding the two passes apart *by discipline, not by the harness* — because the contamination
   arrives by injection, ahead of the bundle, so no bundle shape reaches it.
2. *Warm-source drift is unreported (RISKS #18).* `record` re-hashes the artifact and refuses a
   change; warm sources get no equivalent. (A whole-bundle `context_hash` was written to every
   receipt and **never verified**; R-2 removes it.)

**Settled decisions:**
> **Scope note (round-11 trim, Design — 2026-07-20).** Two of the decisions below were later
> **deferred**: R-2's *warm-drift detection* (R-2 was reduced to the `context_hash` cleanup) and
> **R-4** (the wrong-copy warning). The bullets stand as the **original** settled Need; the trim
> and its rationale live in DECISIONS ("M7 Design settled", 2026-07-20) and the deferred hazards in
> RISKS. **M7 ships R-1, the `context_hash` deletion, and R-3.**
- **The two-pass is an honest convention, not an enforced gate.** M7 does *not* split the bundle.
  A cold read cannot be forced against an agent that arrives pre-injected and holds `Read` — the
  same blacklist shape (*a claim about the complement of a set we don't control*) that failed
  three times in M5's hook contract. So α-2 is **closed by making the harness honest about it**,
  not by new machinery: no shipped text will claim a cold read is forced, enforced, deferred, or
  achieved (R-1). This applies the canary's own doctrine one level up — *catch the honest mistake,
  accept the model can read the file too.* The split's benefit was conceded unmeasurable and its
  measured harm was zero, against a real cost column (a warm canary, a read-warm-first incentive,
  a marker-schema hazard, a rewrite of a passing ordering test, and a ripple through the pinned
  `challenger.md`); T2 does not buy that.
- **Warm drift is reported — durable, visible, never refused (R-2).** `record` names a changed
  warm source, still writes the receipt, exits 0. Durable = recorded in the receipt beside the
  hashes; visible = also on **stderr** (the operator's standing surface for harness-to-agent
  signal, `_print_root`, 2026-07-16), because `cmd_status` prints no other receipt field. The
  message claims only that *the bundled bytes differ from the file now* — never that the challenger
  read stale context (its own `Read` reaches the live file regardless); claiming the stronger thing
  would be the overclaim R-1 removes. Refusing was **rejected** (operator): it costs a full
  re-round for editing one's own notes, and `OPERATOR.md`'s two recorded mid-task edits both
  happened *because a challenger flagged the file* — drift is the file's designed response to a
  round, not an edge case.
- **The false fact in `OPERATOR.md` is corrected, and `global_habits` re-decided (R-3).** M7
  carries the operator's corrected statement (it does not derive it) and re-decides the
  `global_habits` token — keep, change, or retire — against the corrected fact. The seam worth
  naming: `OPERATOR.md`'s errors so far are all *platform* claims (0-for-2), while its *habit*
  claims have held.
- **The harness warns when run from the wrong copy (R-4 — a conscious exception).** When the
  running copy is not the deployed one and it walks up onto a live marker, it says so — warn,
  never block. This exists because the 0.4.0 pin (below) is discipline the operator cannot enforce
  on the agent typing half the commands, whose working directory drifts on its own. `BUNDLE` is
  already `__file__`-relative (`:51`), so the script knows where it lives; how it learns the
  *deployed* location is Design's.

**Scoped out — every item with a door:**
- **To M8 (the record's identity):** `#15` (`prior_settled` hands later challengers a draft
  labelled "settled record"), vouching the placed block, and the entry's second audience. **This
  holds the only measured harm in the theme** (n=1, observed live) — deferred on *cost*, not
  merit: it needs a block reader the engine lacks, architecture's per-section shape, and carve-outs
  for steps that never publish. M8 inherits the three-way choice `RISKS.md:149-151` names, which
  M7 does not pre-settle.
- **By the theme test** (*fidelity of what a challenger is shown*): **RISKS #24**, the
  **skip-warner**, an **install-side guard in `sync.py`**, and **built-in reviewers** — each
  re-homed to the next milestone touching the deploy/control layer; if none is proposed by the
  milestone after M8, each is taken up alone or explicitly closed. **R-4 is the stated exception**
  to this rule — its hazard strands *this milestone's own task*, which is the distinguisher
  (proximity, not evidence).
- **RISKS #26** → the sharing milestone. **RISKS #25** → out as work, live as a hazard (M7 edits
  `claude/workflow/`, the ungated interior).

**Constraint — surgery on its own table.** M6 bought safety with "no change to `workflow.py`"; M7
cannot (R-2 and R-4 edit it). The deployed copy **stays at 0.4.0 for the whole run**; `install`
only after `reset` closes the task. This is discipline, not construction (RISKS #19), and R-4 is
the one part that is construction — covering the route discipline was never going to reach.

**Proof bar (T2):** by **search** — no in-scope shipped text claims the challenger knows only the
bundle or that a cold read is forced (reported "N of N"). By **test** — the R-1 block ships
present, cross-file-equal, and the old over-claims absent (`test_workflow.py`); `context_hash` is
written to no receipt; the artifact and canary gates still refuse; **the suite stays green; the
count grows** (currently 258/258; no bundle change means the ordering assertion now stands as a
regression test). By **review** — `global_habits` is retired, and `OPERATOR.md` reads true against
the measured injection facts. **Live, after close** — a fresh post-`reset` task's `prepare`/`record`
behave with no `context_hash` (owner: the operator, first task after M7).
<!-- WF:need:b86710c6:end -->

<!-- WF:judgment:b9a87ab6:start -->
### 2026-07-17 — M6 Judgment: transport & packaging — GO

The built directory-whitelist transport (Implementation, task `b9a87ab6`) **meets the Need**
(draft-need §8). Verdict: **GO**, settled with the operator after one challenge round.

**Proof bar — the testable items all pass** (full suite 250/250; new `test_sync_bundle.py`, 45 checks):
directory deploy with no `sync.py` edit (1); fail-loud with teeth — a stray HALTS, a missing named entry
REPORTS + exits non-zero, resolved roots + a shipped/skipped/reported summary print (2); no junk either
direction (3); capture + status work under the new model (4); version recorded, 0.4.0 + CHANGELOG (6).
Self-hosting (8) is proven by this in-repo dogfood — honestly a **five-formally-challenged-steps + one
ad-hoc fidelity review** pass (Implementation earns no formal challenge by design), not six-of-six.

**Two live items sequenced, not gaps.** Proof-7's live half (a fresh session actually *proposing* the
workflow on a qualifying task) is **accepted now on the testable half** — the start-trigger + `workflow.py
start` text is in the shipped core — and **observed after deploy**, since it is only observable once the
core is installed (i.e. downstream of proof-9). Proof-9 (live install clean) is a **Shipping** act (needs
the operator's approval; installing mid-milestone is barred by RISKS #19).

**Honesty caveats (challenger, folded).** The halt / report / orphan paths are proven in temp dirs; the
one live observation was a happy-path read-only `status` run. The non-zero exit's "teeth" also surface as
printed warnings + the halt (not only `$?`) — which matters, since these commands are run by Claude as
much as by the operator. The P2 deploy-doc fix is verified: `ARCHITECTURE` Components + Contracts
rewritten; `## Stack` checked (no MANIFEST reference — nothing to fix); `README` + root `CLAUDE.md` +
`RISKS` #1/#8 + `CONTRIBUTING` updated.

**Decisions settled with the operator.**
- **C3 — capture semantics.** Design's **F2 supersedes** the Need's looser "pull back the bundle-owned
  paths": capture walks the **repo's ship set**, so a file deleted from the repo but still live is not
  resurrected — it is reported as an orphan (exit 0). The code already matches; no change.
- **W1 — keep install's per-file `*.bak` backup.** Kept: cheap; restores the exact prior live bytes after
  a bad deploy (faster than a git-checkout + reinstall); consistent with the Need already ignoring `*.bak`
  on capture. Revisit at the sharing milestone.
- **Migration test (M4).** Kept as a **subset** check (the original 13 files must still ship; additions
  allowed) rather than `==`. Bounding the ship set from *above* is exactly the interior-churn the design
  consciously accepted (a scratch file inside a named dir ships) — enforcing it here would fight M6's core
  feature. Left as an M7+ concern.

**Deferred to Shipping (hand-written).** Deploy to live `~/.claude` + confirm the workflow still fires
(proof-9) and observe proof-7-live; harvest the new risks — **interior-churn** (a scratch file inside a
named dir ships; sharpens at M7+) and the **gitignored-secret** cost of cutting git (revisit at sharing);
update `RISKS` / `PLAYBOOK` / `CHANGELOG`; commit.
<!-- WF:judgment:b9a87ab6:end -->

<!-- WF:need:b9a87ab6:start -->
**M6 — Transport & packaging · Need settled (2026-07-16, task `b9a87ab6`).** Dogfooded
in-repo through the live workflow; converged over four adversarial challenge rounds (three
material-finding, one clean confirmatory).

**The need — two jobs, not one grand cause:** the workflow shipped (M1–M5) but its packaging
and docs never caught up.
1. *Silent-drop (latent).* `sync.py`'s per-file `MANIFEST` silently never-deploys any bundle
   file you forget to list — the exact "silently green" failure class the methodology exists
   to kill.
2. *Stale core (observed).* The always-loaded shipped core (`claude/CLAUDE.md`,
   `METHODOLOGY.md`) and `VERSION`/`CHANGELOG` don't record the now-live workflow, so a fresh
   session or a second machine can't discover it (violates P2).

**Settled decisions:**
- **Plain `~/.claude` bundle only** — a plugin/marketplace form is deferred until an actual
  decision to share (RISKS #8 is M6's; sharing-safety is the deferred milestone's).
- **Deploy whole directories**, retiring the per-file *enumeration of directory contents*; a
  short, stable named-root-files list survives for files that live in no directory.
- **Coverage principle (ship-side):** everything under `claude/` is *shipped* (named dirs +
  named root files), *ignored* (explicit junk list incl. `__pycache__`, `*.pyc`, `*.bak`), or
  *neither → a coverage gap*; ignore takes precedence over ship. `capture` runs over
  bundle-owned paths only (its source, live `~/.claude`, legitimately holds far more).
- **Fail loud with teeth:** a coverage gap makes the command **exit non-zero** — not a warning
  buried in a `Done.` success (which is what today's `! missing, skipped` already is).
- **Additive copy; pruning deferred** — never delete on the target side (no destructive
  convergence over `~/.claude`).
- **Docs:** the shipped core gains the workflow **start-trigger + how-to-run** (the static
  stand-in for the deferred M7 skip-warner); the full six-step loop goes in `METHODOLOGY.md`;
  the repo's own deploy docs (root `CLAUDE.md` gotcha, `ARCHITECTURE.md`, `README.md`) are
  corrected in the same turn (P2).
- **Version → 0.4.0** — breaks the long-held 0.3.x series to record the workflow's arrival;
  stays pre-1.0 ("living hypothesis", M7 pending).

**Explicit non-goals:** no plugin; no blacklist "ship-all-except"; no destructive prune of
`~/.claude`; no `settings.json`/activation change; no change to `workflow.py` (keeps
repo↔deployed drift at zero, sidesteps RISKS #19); no skip-warner (M7); no core-doc size cap
or `sync.py` subfolder handling (both would invent absolutes against stated habits).

**Proof bar (T2) — test/local:** directory-deploy without editing `sync.py`; coverage-gap →
non-zero exit + report; no junk shipped or captured (both directions); `capture`/`status`
work under the new model; tests green; `VERSION`/`CHANGELOG` bumped; and by **review** — the
shipped `METHODOLOGY.md` loop docs and the repo's own deploy-doc corrections are present and
correct. **Live bar:** start-trigger text present in the shipped core and a fresh session
proposes the workflow unprompted; M6 self-hosted in-repo (closes RISKS #16); `sync.py install`
deploys clean to live `~/.claude` and the workflow still fires.

**Built in-repo, live** — the first milestone developed with the nudge + status line watching;
discipline held: no `install` between a step's `prepare` and `record` (RISKS #19).
<!-- WF:need:b9a87ab6:end -->

**2026-07-16** — **M5 (control layer) — COMPLETE and DEPLOYED.** The six-step workflow now fires on its own:
a workflow-aware status line (`wf:<step>:<state>`, honest `fresh`/`stale`/`missing`) and a `UserPromptSubmit` +
`SessionStart` nudge that tells the *model* a challenge is owed — plus the D-2 rooting fix that made one global
install possible. Installed into `~/.claude` (`sync.py install` + `enable-workflow all`) and proven **live**:
both signals render on screen in a real session (the nudge oriented a fresh, context-free Claude, which then
refused to advance a hollow draft), inert with no task open, breakage shows as `wf:ERR` and never blocks,
latency +7–16 ms over a 55 ms baseline (recorded, not gated), and one command removes it cleanly. All 11 of the
Need's proof items are met (item 4, the skip-warner's, descoped with the piece → M7); 205 checks green. Full
account in the Decision Log and the `WF:judgment` verdict below; new residuals are RISKS #20–24. **The active
code milestones (M1–M5) are done; later milestones remain — see `docs/WORKFLOW.md`.**

<!-- WF:judgment:796664b9:start -->
**2026-07-16** — **M5 (control layer) — Step 5 (Judgment) recorded.** Held the built control layer
against the Need's own 11-item proof bar (§8). **The build is correct and complete:** the two ambient
pieces (a workflow-aware status line showing `fresh`/`stale`/`missing`, and a `UserPromptSubmit` +
`SessionStart` nudge that tells the *model* a challenge is owed, once), the **D-2 rooting fix** that
makes them possible, and the `sync.py` wiring. 205 checks green (was 124); each of the four
Implementation blocks was cleared by a full five-hat attacker team (fidelity / bugs / verify / simplify /
security), every finding fixed and regression-tested; the rooting fix was demonstrated **live** — the
shipped code, invoked from outside the project, resolved *that project's* marker and advanced it.
- **But the proof bar is deliberately a *live* bar, and 7 of its 11 items are not yet met.** Closed:
  #1 rooting-by-measurement, #4 skip-warner (descoped with the piece, → M7), #9 suite green + grown,
  #11 the three M4 debts homed in `WORKFLOW.md`. **Unmet — and gated on the install:** #2 both signals
  *fire in a real session* (registered / executes / output-honored — the M2 trap: green units, inert
  live), #3 inertness by a live control, #5 every state forced on the *real* status line, #6 the nudge
  shutting up across real turns, #7 breakage observed live, #8 latency re-measured, #10 installed / used
  / reversible.
- **Verdict: the code half is proven; the live-proof half is exactly Shipping's mandate.** The Need is
  explicit — "the sandbox is a filter before the install, *not a substitute for it*." So **M5 is not
  done** until Shipping installs into `~/.claude`, observes both signals firing in a live session,
  re-measures latency, and shows the one-command removal. Recorded on a **human override** (the
  independent Judgment challenger was consciously skipped — the build was already cleared by 15 attacker
  passes). Advanced judgment → shipping. Live `~/.claude` still untouched; not committed. **Step 6
  (Shipping) next.**
<!-- WF:judgment:796664b9:end -->

<!-- WF:need:796664b9:start -->
**2026-07-15** — **M5 (control layer) — Step 1 (Need) settled.** Opened M5 and ran its Need on the real
machinery. **What M5 is:** the three ambient pieces that make the six-step workflow fire on its own — a status
line showing the current step *and* its honest `fresh`/`stale`/`missing` receipt state; a `UserPromptSubmit`
nudge telling the **model** (not the human) that a challenge is owed, once rather than every turn; a
`PreToolUse` warner on code written before Implementation — **plus the rooting fix without which none of them
can work**, the `sync.py` wiring, a live smoke-test, and **the install**.
- **The concrete blocker.** `workflow.py` line 40 is `ROOT = Path(__file__).resolve().parent`: every path — the
  marker, every draft — hangs off *the script's own folder* and ignores where you are standing. A global status
  line would hunt for the marker under `~/.claude/` and print "no task open" in every project, forever.
  **Reproduced live** in a hook prototype: it read the project path out of the payload correctly, then the import
  ignored it and found nothing. This is **RISKS #16 in a second place**, and the sandbox is the one shape where
  it does not exist — M3 and M4 ran in a single folder where script, docs and state sat together, so
  `__file__`-rooting worked and the defect never showed. Not a feasibility question: the platform hands the
  project path over on stdin. *Which* mechanism, and how `ROOT` stops being `__file__`-derived without breaking
  the settled CLI contract or the 124 checks, is Design's.
- **Human ruling — latency is NOT a design constraint.** Told a globally-installed hook costs **~140 ms per
  prompt and per file write in every repo**, including repos with no task open: *"why should I fucking care about
  losing 0.1 seconds? I can work in as many repositories as I like."* Now in `OPERATOR.md`. Inertness stays
  non-negotiable **as a behaviour** — no marker, no sound — but its cost is accepted, which points Design at the
  simple answer (one global install) and keeps his existing status line working. The ruling killed an absolute
  **the document had invented and the operator never asked for** ("must feel exactly like plain Claude Code"),
  discovered unmeetable and then defended across rounds by three separate wrong latency budgets.
- **Scope out, recorded.** **RISKS #15** — needs re-homing; it landed on M5 by date, not subject, and M5's honest
  effect is a narrow tilt the *wrong* way (the nudge makes the honest path's owed round arrive sooner while the
  cheap path stays as invisible as today). **RISKS #11** — inert, contingent on "no hook writes what the script
  owns"; reopens if Design proposes one. Plus M4's three deferred items, which M5 owes a *written home*, not an
  implementation.
- **The question Design must answer, and it is empirical:** which channel — if any — tells the human *why*
  **before** he answers. Ordering is the whole requirement; an explanation arriving after the write fails as
  completely as none. Four candidates, `systemMessage` most promising (a universal exit-0 field emitted *beside*
  `additionalContext` — one invocation, both audiences). **An honest fail is allowed:** the piece then ships as a
  pause with its limits recorded, or does not ship, and the human rules again on evidence.
- **Proof bar (11 items).** Rooting proven by measurement; each of the three signals proven **registered /
  executes / output honored** as three separate questions (in M2 a nudge passed two green unit tests while
  silently inert live); inertness proven by a **control**; the skip-warner's reason judged legible **by a naive
  reader on a captured artifact, with the reader's prompt recorded**; breakage observed with **no result written
  in advance**; latency **re-measured and recorded, not gated**; installed, used, reversible.
Converged clean on the **ninth** round (findings 7 → 8 → 5 → 4 → 5 → 3 → 1 → 3 → 0). Sandbox dogfood; live
`~/.claude` untouched; not committed. **Step 2 (Design) next.**

**Corrected 2026-07-16 (M5 Design D-6; six corrections applied to the Need draft):** M5 ships **two**
ambient pieces, not three — the `PreToolUse` skip-warner was dropped on measured evidence (no channel
puts a reason on screen at the moment of a permission decision) and re-homed to **M7**. The proof items
and the "which channel warns the human" question above resolve with it. Steps 2 (Design) and 3
(Architecture) have since settled — see the Decision Log and `ARCHITECTURE.md`'s `control-layer` section.
<!-- WF:need:796664b9:end -->

**2026-07-15** — **M4 (complete the step set) — COMPLETE. Step 6 (Shipping) settled; the six-step machinery is
built.** The Shipping challenger found **no blocking issues** and verified rather than accepted — it re-ran the
suite itself (124/124), read `sync.py`'s MANIFEST, and checked the diff stats against the claim. Its three
material findings are closed: the **self-hosting gap** recorded (RISKS #16 — `ROOT` is the script's folder, so
every live proof ran on byte-identical sandbox *copies*; "proven on the real docs" honestly means "proven on
their exact bytes"); the **rollback demonstrated** rather than argued (stashing all of M4 leaves a clean tree,
a parsing pre-M4 script, and 0 anchors in all three docs — so a revert is provably clean); and the **ephemeral
evidence trail** harvested into a durable PLAYBOOK recipe. Two minors → RISKS #17 (two writes raise a raw
traceback — accepted: they fail *loud*, never silently green). **The harvested lesson:** the live smoke-test is
what pays — budget for it every milestone, and verify every fix with a control. **M4 ships the publish engine +
four rows + 124 checks + the synced record; it is NOT deployed** (`sync.py`'s MANIFEST doesn't ship
`workflow/*` — RISKS #8, M6), so it has zero live blast radius. **M5 (hooks + status line) next**, inheriting
RISKS #15 and #17.

**2026-07-15** — **M4 (complete the step set) — Step 5 (Judgment) settled: GO. The live smoke-test passed and
paid for itself.** Discharged M4's one owed item — the dogfood had proven the chain with a *scripted*
challenger, so "end-to-end" only covered the deterministic half. Walked all four new rows with **real spawned
Sonnet challengers** in a sandbox seeded with copies of the real docs. Bar met on all five items: 4/4 challengers
echoed a fresh canary verbatim; every publish was byte-surgical (stripping the blocks reproduced all three
originals exactly); **twelve real refusals**; the three publishing rows advanced through the gate without
`--force`. It found **two things 121 deterministic checks could not** — a scripted challenger does only what it
is told, a live one reads its whole environment. **Fixed:** `prepare` never cleared the previous round's
`challenge.md`, so two live challengers read the prior verdict and reported it back as "corroboration" —
contamination dressed as independent confirmation (the mirror of the entry bug, one file over; proven with a
control against the pre-M4 script). **Documented (RISKS #15, deferred to M5):** later steps challenge a record
that lacks every earlier correction, because `prior_settled` feeds the *drafts* while corrections live in the
*entry* — and folding one back into a draft flips its receipt stale. Not a code bug; its fix reopens a settled
design decision. **124/124 on 3.12.7.** Sandbox only; not committed. **Step 6 (Shipping) next — the commit.**

**2026-07-15** — **M4 (complete the step set) — Step 4 (Implementation) built + settled.** The publish subsystem
is built (the data-driven `_place_block` engine + the four review rows + migrated tests + seeded real docs) and
hardened by a full Step-4 red-team: the team of attackers plus four convergence rounds found and fixed **eleven
blocking defects** — an ungated publish, a stale/cross-scope entry publish, and the code-fence fail-closed guard
defeated five ways (cross-validated against the CommonMark reference parser by the round-4 red-team). **121/121
checks on Python 3.12.7**, including a committed read-only test proving the real docs are valid publish targets
(unmutated). Caveat: the four new rows' end-to-end tests exercise the *deterministic chain* only — a live
real-challenger smoke-test against a new row is owed. By hand; sandbox only; not committed. **Step 5 (Judgment) next.**

**2026-07-14** — **M4 (complete the step set) — Step 3 (Architecture) settled.** By hand; a fresh challenger
attacked the internal structure over **two rounds** (grep-verified against the real code/docs), converging
clean. Settled: one `_place_block` core (identity-match + fail-closed guard + replace) with a 2-way insert
(`prepend` for logs; `append_section`, stable order, for reference sections); publish schema `{mode,
doc_target, block_key, anchor_slug}`; `--new`/`--update` intent for section writes (fail-closed on mismatch;
the wrong-valid-slug residual accepted as human-diff-gated); **both** halves of RISKS #12 (fence carve-out +
key-agnostic entry guard); manual one-time anchor seeding with concrete placements; the old publish path
retired; an honest test migration. **Step 4 (Implementation) next** — the code. Not committed.

**2026-07-14** — **M4 (complete the step set) — Step 2 (Design) settled.** M4's Design step ran **by hand**
(the `design` row is one of M4's own deliverables; the machinery dogfood resumes per-row at Implementation).
A fresh challenger attacked over **three rounds** against the real `cmd_publish` and docs — breaking three of
four first-draft recommendations, then converging clean. Settled: **one sentinel engine** — both-ends-identity
markers `WF:<key>:<scope>:start/end` parameterized by `(scope: task_id | section-slug) × (placement: prepend |
replace-or-create)` — covering **log-accumulate** (fixes the cross-task clobber) and **sectioned
replace-or-create**; **seeded per-location anchors** (`WF:anchor:<slug>`, not fragile headings); **Shipping
publishes nothing** (a second exception; its docs stay human-curated); the cold bundle unchanged. Proof #4
amended (Shipping proves through `record` only). **Step 3 (Architecture) next.** Not committed.

**2026-07-14** — **M4 (complete the step set) — Step 1 (Need) settled.** Opened M4 and ran its Need step as a
dogfood **on the real M3 machinery** — the first non-toy run of `workflow.py` (`start → prepare →` a real
challenger over **three rounds** `→ record → publish → advance`), the canary/receipt honest floor live throughout.
- **Scope (human-sliced this session):** build the **four remaining review-style rows**
  (`design`/`architecture`/`judgment`/`shipping`) as data, and generalize `publish` to the document **shapes**
  they truly write — **log-accumulate** (a dated-log prepend that accumulates across tasks) and **sectioned
  replace-or-create** (region-anchoring). **Deferred, recorded:** Step 4's built-in-tool attacker team, the
  research-helper, and forcing the cold read (α-2); the deferral criterion is *mechanism* (a genuinely different
  attack mechanism), not effort.
- **A real bug the challenge surfaced:** M3's `need → OVERVIEW` publish matches its block by sentinel **key
  alone**, so a *second* task would clobber the first task's entry — `need → OVERVIEW` is itself a log-accumulate
  target (RISKS #12). M4's log-accumulate mode fixes it while preserving the proven single-task behaviour.
- **RISKS #12 fence half (human ruling):** the residual "sentinel-shaped line inside a code fence" path is made
  **fail-closed (refuse), never a silent overwrite**; full fence-aware parsing stays a narrowed, still-open risk.
- **Proof-of-success:** every new mode proven surgical at the **byte level** on real docs (LF + CRLF, cross-task
  no-clobber, fail-closed on malformed input); each of the four steps dogfooded end-to-end; the 44 checks stay
  green + new tests, on Python 3.12.
- **Open for Design/Architecture:** the log-accumulate mechanism (task-scoped sentinels?), region-anchoring
  bounds + create-if-absent, Shipping's scope + cross-file partial failure, and whether the growing cold bundle
  needs a selection policy.
Converged clean over three challenger rounds (findings 9 → 2 → 0). **Step 2 (Design) next.** Sandbox dogfood;
live `~/.claude` untouched; not committed.

**2026-07-14** — **M3 (walking skeleton) — Step 4 (Implementation) built + proven.** The production
Need-slice machinery is built and passed its bar end to end. `workflow.py` (the M2 spine hardened + the
two-halved `RECIPE`, the α-1 `prepare`, the fail-closed `publish` verb, a `record` TOCTOU guard), plus the
extracted `rulebook.md`, `challenger.md`, `conductor.md`; a harness drift-guard and three test suites
(**44 checks**) round it out. Built in small blocks, each red-teamed by the Step-4 **team of attackers**
(four context-free lenses + a fidelity attacker), with a **second adversarial round** verifying the fixes —
which caught real defects (a Windows CRLF flip, sentinel corruption, a non-ASCII crash, a `record` TOCTOU, a
case-collision) and even a Python-3.12-vs-3.13 API trap the tests exposed. Proven on a toy Need over **three
real challenger rounds** that genuinely converged: each revision staled the receipt and blocked `advance`
until re-challenged (proof #1), `publish` re-settled idempotently to one block (proof #2), the forced-failure
suite covers the three `record` modes (proof #3), and replication-readiness holds for all five review-style
steps (proof #4). Residual minors → RISKS #10–12. **All in the isolated test project; live `~/.claude`
untouched; not committed. Next: M4.** Detail in DECISIONS (2026-07-14).

**2026-07-14** — **M3 (walking skeleton) — Step 3 (Architecture) settled.** The thin Need-slice structure,
settled over **three challenger rounds** (Sonnet, resumed; converged clean). Two human decisions: **A-1** —
the script bundles the extracted nine-rule rulebook into the challenge package, so the rules are guaranteed
present in the one file the challenger provably reads (over A-2's model-mediated path-read, a silent miss);
**D-1** — a new `publish` verb owns the settled-doc write (model drafts prose, verb places it between
markers and refuses rather than corrupt a malformed doc), leaving the M2-settled verbs untouched — the same
"don't churn settled contracts" principle as last step's α-1 (over folding it into `advance`/`record`). The
challenger's central catch, landed **twice**: the "add one row per step" replication promise over-generalized
— now honestly bounded, with the challenge spine frozen for the **five review-style steps** and both recipe
halves naming **Step 4 (Implementation)** as their exception → M4. Full rationale in DECISIONS (2026-07-14).
Architecture is written into `ARCHITECTURE` ("M3 walking skeleton — the Need slice"). **Step 4
(Implementation) next.** Not committed yet.

**2026-07-14** — **M3 (walking skeleton) — Step 2 (Design) settled.** Chose **α-1** (ordered-visible
cold/warm delivery — the challenger reads one bundle and returns cold-then-warm verdicts; honestly
*surfaces* whether a cold read happened, does **not** force it; forcing deferred to an observable
trigger — warm-set growth or the M4/M5 control layer — anchored on the WORKFLOW M4 build-plan line)
over α-2 (presence-sequenced *forcing*, which would extend the M2-settled `prepare`/`record`/gate
contracts). Chose **β-2** for auto-docs (the model drafts the settled-Need prose; the script places it
between sentinel markers — prepend-newest-first on first write, replace-in-place on re-settle;
structural idempotence meets proof #2). Converged over **three challenger rounds**; the recommendation
**flipped α-2 → α-1 mid-cycle** when the challenger disclosed α-2's settled-verb cost — the adversarial
process working as designed. Full rationale + the conscious *no-clean-trace* acceptance in DECISIONS
(2026-07-14). **Step 3 (Architecture) next.** Not committed yet.

**2026-07-14** — **M3 (walking skeleton) — Step 1 (Need) settled.** Opened M3: build the *real*
machinery for ONE step (Need), thin but complete, to prove the builder -> challenger -> judge ->
auto-docs pattern before replicating it for the other five steps (M4). Run as the six-step dogfood;
**the Need settled after five challenger rounds** (findings converged 11 -> 4 -> 1 -> 0-clean).
- **What the Need-step skeleton must do:** conduct the Need loop from the marker + conductor
  (survey -> draft -> `prepare` context -> spawn challenger -> `record` -> human settles ->
  `advance`); extract the nine challenger rules into **one shared rulebook**; assemble
  **verified-correct challenger context** with an *honest* cold/warm split (the canary proves the
  context was *read*, not that both passes ran); spawn **one adaptable attacker**; write an **honest
  receipt** with a load-bearing failure path (no false green); **auto-write the settled Need into
  `OVERVIEW`**; **gate advancement** on a fresh receipt; ship **production-quality, bundle-destined
  code** proven in an **isolated test project** first.
- **Not in M3** (scoped out): the other five steps and region-anchoring (M4); the ambient surface —
  status line, both hooks including the nudge, and the skip-warner (M5).
- **Proof-of-success:** end-to-end on a toy Need task over >=2 rounds (a revised draft stales the
  prior receipt and *blocks* advance until re-challenged); auto-docs idempotent; all three `record`
  failure modes read honestly missing/stale; replication-ready (a single-writer step needs no
  hash-gate edit; a shared-doc step needs region-anchoring — M4).
- **Key judge calls:** nudge -> M5; auto-docs `OVERVIEW`-only; region-anchoring reopened M3 -> M4
  (trigger is *single-writer vs. shared*, not in-place-vs-log). Full detail + the reopen in DECISIONS
  (2026-07-14). **Paused before Step 2 (Design)** at a clean checkpoint; not committed yet.

**2026-07-14** — **M2 complete: the live smoke-test passed, M3 unblocked.** The condition on M2's "go"
verdict — hooks and status line actually firing in a real session — is now met. Launched Claude Code in
the isolated spike and confirmed all three live: the status line (`wf: [need!]`), the nudge (injects the
challenge reminder), and the skip-warner (gates an early code write). The test **earned its keep** — it
first caught a real bug: the nudge was silently inert because it printed a bare `additionalContext`
object instead of the `hookSpecificOutput` wrapper Claude Code requires (and even the same-day earlier
fix was wrong); the unit tests passed through both because they asserted an *assumed* output shape.
Fixed and re-proven live. Honest caveat: the skip-warner gates but its reason text doesn't surface (a
generic prompt) — an M3 detail. The residual firing-rate risk (~70–80%, model-mediated, unforceable) is
unchanged and handled by design (RISKS #9). Full detail in DECISIONS (2026-07-14).

**2026-07-14** — **M2 (technical design + de-risk) is done — judged go-to-M3 *with conditions*.** The
machinery was designed (see `ARCHITECTURE` "Workflow machinery") and de-risked with a throwaway spike:
the deterministic chain (marker lifecycle, fail-closed receipts, the advance-gate, honest
fresh/stale/missing) works every time with no false-green path; a with/without-context control showed
the challenger's context delivery is load-bearing; and verifying the hook payload schemas against the
docs caught and fixed a real bug (a nudge that would have been silently inert live). **Condition for
starting M3:** a short live smoke-test — the hooks and status line actually fire in a real session, and
the marker's start→advance→reset transitions read from a fresh chat. Firing is model-mediated
(~70–80%, unforceable) by design; the machinery's job is to make a miss **visible**, not prevent it.
Dogfooding M2 also sharpened the challenger rules themselves (see `WORKFLOW.md` rules 3/5/6). Full
detail in DECISIONS (2026-07-14).

**2026-07-13** — Building the six-step workflow's own machinery (`docs/WORKFLOW.md`, milestone
**M2** — technical design + de-risk), run as a full six-step dogfood (builder + a fresh challenger
subagent per step + human judge). **Step 1 (Need) is settled** after three challenger rounds:
- **What it is:** machinery that makes the six-step workflow *run on its own* at the right moments
  instead of relying on memory, stays light on trivial work, and — because the parts that fire it are
  model-driven and will sometimes fail — treats its real job as making **every failure visible and
  hand-recoverable**, not firing perfectly.
- **Must do:** know the current step from an explicit **per-task marker** (not inferred from which repo
  docs are filled — those are already full across tasks), with a full lifecycle (created at task start
  by a deliberate human bootstrap, advanced when a step settles, reset between tasks; absent = inert
  here); show the step *and* whether the challenge actually ran (a receipt emitted by the challenger,
  never self-reported by the main model); auto-hand the challenger the correct context from a fixed
  recipe, verifiably; give step guidance at the right moment; soft-warn on skip-ahead (never block);
  write each doc *per type* (prepend the logs — DECISIONS/RISKS/CHANGELOG; update the living docs —
  OVERVIEW/ARCHITECTURE — in place), gated on human acceptance and self-contained for the next
  context-free subagent; be inert in non-workflow repos.
- **Must NOT:** drive the flow with typed `/` commands; hard-block; touch/corrupt the live `~/.claude`;
  feed the challenger empty/wrong context; nag in unrelated repos; commit or push without approval.
- **Entry is a human-owned bootstrap:** starting a workflow task is your deliberate act; not starting
  is a choice, not a silent failure — the visibility guarantees apply once a task is engaged.
- **Honest reliability model:** *deterministic* = detect/show the marker, deliver guidance text, write
  docs. *Model-mediated* (each can fail independently, so each needs its own visible signal or an
  honest "not done") = advance-on-settle, fire the challenger, assemble correct context, and
  act-on-guidance — this last has no signal of its own; it surfaces only via the challenge on the
  builder's output (the weakest link).
- **Proof-of-success (how we'll know M2 worked):** every model-mediated failure is visible and
  hand-recoverable — shown on a real task with a **planted flaw only an `OPERATOR.md`-fed challenger
  could catch** (plus a without-context control confirming the catch disappears), the challenger's
  *written output* getting the credit; the marker's **transitions** (start → advance → reset), not
  just a snapshot, working from a fresh chat; each event forced to fail to confirm the status honestly
  reads "not done" (never a false "it ran"); raw firing rate **made visible, not measured to a
  threshold,** on **natural** tasks as a secondary "how often you'd step in" signal. **M2 de-risks:** (a) the per-task marker lifecycle,
  (b) auto-firing with verified-correct context, and (c) whether the platform allows a **deterministic,
  un-forgeable capture** of what a subagent ran on (else receipts collapse to self-report). **M2 is now complete (2026-07-14 — see the top status entry).** Step 3
  (Architecture) settled 2026-07-14 (see DECISIONS + the "Workflow machinery" section in
  ARCHITECTURE): one `workflow.py` script is the by-convention sole author of every signal, with a
  per-task marker, two read-only hooks, and a status line, all isolated in a test project — and the
  challenge-ran light is now honest-**self-reported permanently** (cruxes (b)/(c) resolved by
  reasoning: a true "verified" is unreachable while the model spawns the challenger, so the spike
  tests only that the canary catches a wrong-context run).

**2026-07-13** — Piloting the six-step adversarial workflow by hand (`docs/WORKFLOW.md`, M1) on its
first real task: a new **`sync.py status`** command. Working through Step 1 (Need) reshaped what the
command should be:
- The original idea (from RISKS #3) was to warn that `install` might overwrite live edits you forgot
  to `capture`. But the sole developer **always edits in the repo and then installs — never edits the
  live `~/.claude` files directly** — so that overwrite never actually happens. That framing is
  retired (see RISKS #3).
- **What `status` does instead:** a **report-only** command (it never commits, pushes, pulls,
  installs, or edits anything) that tells you, in plain English, where you stand across the whole sync
  chain — **GitHub ↔ your repo ↔ your live `~/.claude`** — and what to do next. It reports every
  condition that applies at once (not just one), and degrades gracefully when you're offline, have no
  GitHub remote, or are on a plain (non-git) copy — it says so instead of pretending you're in sync.
- **Situations it reports:** in sync; uncommitted changes; commits not yet pushed to GitHub; GitHub is
  ahead (pull); you and GitHub have diverged; and — the part no git command can see — your live
  `~/.claude` is behind the repo because you haven't run `install`.
- **How we'll know it's done:** on a throwaway setup, each situation above produces the right
  plain-English report, and the command changes nothing (no commit/push/pull/install, no edits to your
  files or `~/.claude`).

**Built and verified** (2026-07-13): `sync.py status` is implemented and passes an end-to-end test of
every situation on throwaway repos plus a fake `HOME` — 17/17 checks, including a proof that it writes
nothing to `~/.claude` or the working tree. Still to do: a version bump, a `CHANGELOG` line, and the
commit/push (the commit is the user's to approve). Side finding logged in `DECISIONS.md`: a file's
modification time is **not** a safe signal for "which side is newer" (git restamps files on
pull/clone), so the tool never guesses sync direction from timestamps.

**2026-07-13** — Designed a major next direction: an active, six-step *adversarial workflow* — a
*builder* proposes, a separate *challenger* subagent attacks, the human judges, and the docs
self-write. Full design in `docs/WORKFLOW.md`; **not built yet** — next is a by-hand validation (M1)
before any machinery. See DECISIONS 2026-07-13.

**2026-07-13** — v0.3.3: added a custom Claude Code status line (`claude/statusline.py`,
monochrome-green `mdl:… eff:… ctx:… 5h:…`) to the bundle; wired live via `settings.json` and
carried by `sync.py`'s `MANIFEST`. Enabling it on a new machine is still a manual `settings.json`
step (RISKS #7). See DECISIONS 2026-07-13.

**2026-07-05** — v0.1 methodology core committed; standard project docs scaffolded. Transport
is now a single cross-platform `sync.py` (Windows/macOS/Linux), replacing the PowerShell
scripts — roadmap stage 3 done, RISKS #1 closed. Verified end-to-end on both Windows and real
Linux (Ubuntu). Next: sync automation.
