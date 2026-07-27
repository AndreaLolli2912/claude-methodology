# Decision Log

> Why things are the way they are. Add a dated entry whenever a task finishes or a plan is
> executed (newest first). Keep each entry short: what changed and why.

<!-- WF:anchor:decisions-log -->

### 2026-07-27 — The README shows the 21 writing-style rules instead of naming them

**The complaint was "you did not mention the writing rules"; the record says otherwise, and the
substance was right anyway.** They appeared five times (the opening bullet, one sentence under the
core, risk #33, and twice in the roadmap). They were **mentioned and never shown**: the six invariants
got a full numbered list while the twenty-one rules got a five-item sample inside one clause — half the
always-on core, compressed to a subordinate phrase.

**Two omissions were real, not stylistic.** The README nowhere carried the **precedence guard** (style
yields to exact syntax, a canary token, a verbatim quote, a required option-block, or any methodology
invariant), and nowhere stated the **scope** (all natural-language output — replies, docs, comments,
commit messages, READMEs, any language — inherited by every spawned subagent, builder and challenger
alike). A reader could not learn either from the front door.

**Ruled — a grouped subsection under "The always-on core", not all 21 verbatim.** The three groups
(sentence mechanics 1–9, tone 10–18, multilingual 19–21) are stated with their rules named, followed by
the precedence guard and the honest note that this is a steer with no automated adherence signal
(#33). Listing all 21 verbatim was offered and declined: the grouped form balances against the six
invariants without doubling the section.

**A checker's note worth keeping.** The subsection necessarily *contains* banned words ("delve",
"leverage", "utilize", "robust", "seamless") and force-draining qualifiers ("rather", "very", "quite")
and two exclamation points ("Certainly!", "Great question!") — you cannot state rule 14 without naming
what it bans. All sit inside quotation marks as cited examples. **A future zero-banned-words grep over
this README will hit them and must not treat them as violations**; the precedence guard covers exactly
this case. Verified: every hit is quoted, none is a use.

README 481 → 505 lines; em dashes unchanged at 52. Docs-only, no payload touched, so 0.5.4 stands.

### 2026-07-27 — The challenger inherits the session's model and effort (0.5.4)

**The premise was outdated, and measuring it first is what made this a five-line change.** The operator
asked to stop the challenger running on a weaker model. Checked against Claude Code **2.1.220** before
editing: `model` frontmatter **defaults to `inherit`**, `effort` **defaults to the session level**, and
since **2.1.198** subagents inherit extended thinking too (before that they ran with it disabled). The
resolution order is `CLAUDE_CODE_SUBAGENT_MODEL` → per-invocation parameter → frontmatter → main
conversation. The env var is unset here, no payload text passes a model at spawn, and the frontmatter
was absent — so the challenger already resolved to the session's `opus[1m]` at `xhigh`. **The "spawned
Sonnet challengers" of the 2026-07-14/15 records describe an older runtime, not a live defect.**

**Ruled — pin the intent, and pin it the way that *tracks*.** `agents/challenger.md` gains
`model: inherit` and deliberately gains **no** `effort` key. The asymmetry is the point and is
commented in the file: frontmatter `effort` *overrides* the session, so pinning `xhigh` there would
satisfy today's request and silently break it the day the operator moves to `high`. Omitting it is what
"the same effort as me" actually means. Behavior today is unchanged; what the edit buys is that the
intent survives a future default change, and is legible instead of inferred from an absent key.

**Ruled — name and forbid the one path that can still downgrade the attacker.** A *per-invocation*
model parameter outranks the frontmatter (order item 2). A builder that spawns the challenger on a
cheaper model hands the attack to a weaker reader than the one proposing, and **no receipt field
records it** — a model-mediated miss with no visible signal, the class RISKS #9 tracks. `conductor.md`
step 3 and `METHODOLOGY.md`'s challenge step now forbid passing any model or effort override. This is a
written prohibition, not a mechanism: nothing enforces it, consistent with the harness's stated limits.

**Verified.** All twelve suites green, **275/275**, including `test_workflow.py`'s CANON lockstep (38/38)
— the added frontmatter left the cross-file challenger block untouched. Frontmatter re-parsed after the
edit: four keys resolve (`name`, `description`, `tools`, `model`), comment lines skipped, `effort`
confirmed absent. Version bumped across all five guarded sites (`VERSION`, both `CLAUDE.md` headers,
`METHODOLOGY.md`, `CHANGELOG.md`) plus check 14a's hand-maintained literal and the README's two version
statements. `sync.py install` shipped 14 files, exit 0; live `~/.claude/VERSION` reads 0.5.4.

**Honest residual.** Structural validity of the YAML is proven by parse; that Claude Code *re-registers*
the agent from the new frontmatter is observable only in a fresh session, so it is unconfirmed at write
time. And the prohibition above is text a builder can ignore — the same ceiling as every other
model-mediated act here.

### 2026-07-27 — README rewritten from scratch against the 21 writing-style rules

**What changed.** The root `README.md` was rewritten whole, not copyedited. This is the pass that
0.5.3's Judgment consciously descoped when the pilot ruled the evergreen sweep framing-only. Settled
over three rounds of structured questions before a line was written; the operator ruled every call.

**Ruled — the em-dash voice yields to rule 9, for this file.** 0.5.3's Judgment recorded that the
operator's em-dash-dense voice is house style and stopped the style pass there. The operator reversed
that for the README specifically: long multi-clause chains were split into sentences, taking em dashes
from **143 to 52**. The ruling is scoped to this document; the finding that the voice is house style
stands everywhere else.

**Ruled — the risk mirror shrinks to the open set, and its maintenance rule changes with it.** The
README mirrored all 33 rows of `RISKS.md`; it now tables only the **26** entries that are open,
accepted or deferred, and points at `docs/RISKS.md` for the full register. **This changes the mirror
obligation recorded on 2026-07-23:** resolving a risk now means *deleting* its row from the README
rather than editing the status, and two counts in the prose above the table ("26 entries", "all 33")
must move with it. That is a new, unguarded drift surface — no test asserts either count.

**Ruled — the title drops "self-running."** *"a portable, self-running discipline"* claimed in the
first line what RISKS #9 spends a row denying: firing is model-mediated at roughly 70–80% and a hook
cannot force it. The title now reads *"a portable, adversarial discipline"*, and the 70–80% figure
appears once, in the limits. Same defect class the 0.5.0 milestone removed from the harness, found in
the front door.

**Ruled — written for a stranger, so the internal shorthand goes.** Milestone labels M1–M7 appeared
throughout and mean nothing to a reader who never opens `docs/`. They are translated to version
numbers and plain descriptions (0.4.0 shipped the workflow and the directory transport; 0.5.0 made the
harness honest; 0.5.1 added `/start-task`; 0.5.2 added the style rules; 0.5.3 reconciled the docs).
The labels stay in `docs/`. A one-line "personal setup, not a product" caveat now sits in the opening,
with the `~/.claude/CLAUDE.md` overwrite warned again at the install step.

**Two stale facts fixed.** The table called itself *"the full list"* but stopped at **32** — #33 (the
writing-style steer, added 2026-07-21) was never mirrored, which is the drift the old shape invited.
The roadmap stamp read 0.5.3 but never said what 0.5.3 did.

**Structure.** Thirteen sections to ten: "What it is", "How it all connects" and the component map
each re-described the same two halves, and the map duplicated the layout tree it now points at.

**Verified.** Banned words (rule 14) **zero** · rule-4 filler phrases **zero** · every `rather` is
*"rather than"*, the conjunction, not the rule-11 hedge · no `M1`–`M7` · no "self-running" · no
exclamation points · both Mermaid diagrams intact · all nine internal anchors resolve to real headings
· 26 risk rows, numbers and severities matching `RISKS.md` one for one · both command tables re-checked
against `sync.py`'s and `workflow.py`'s registered verbs.

**Honest miss, recorded.** The stated bar was 472 → ~330 lines. Actual: **478** — six lines *longer*,
against 4,926 → 4,820 words. Splitting one idea per sentence adds lines that hard-wrapping does not
give back, and the content the operator ruled *kept* (the challenger's nine rules, the layout tree, 26
risk rows, both diagrams, the contents list) pins the rest. The prose is tighter per word; the file is
not shorter. Reaching ~330 would cost facts, which is the operator's call to make, not the builder's.

The riskiest batch — these files are **deployed and running this task**; the no-`install` constraint is
what kept a repo edit from hot-swapping the live copies (RISKS #19). **4 framing rows** plus the
six-invariant cross-site check. Audit in `.workflow/audit-payload.md`.

**The payload held two internal contradictions the reader docs never had.**

**Ruled — the round rule, `METHODOLOGY.md` realigned to the rulebook.** Its section *"One challenge pass,
then settle"* said *"Default to **one** challenge round per step. Re-challenge only for a … blocking break
— **not for material**"*. That contradicted the challenger's rulebook rule 5 (shipped since M3), the
`challenger.md` agent, `METHODOLOGY.md`'s **own** per-step loop eleven lines earlier (*"that round is the
point"*), and every recorded task (this one 10 rounds, M7 7, M5 9, M3 5). `git log -S` placed the
one-round text at `3286f82` (M6, 0.4.0) in a docs-sync commit — **no `DECISIONS` entry ever ruled it**,
and it appears nowhere in `docs/` but there. Because the change is normative, the operator ruled it: align
`METHODOLOGY.md` to the rulebook — **material findings keep rounds going** — and keep the section's true
half, the guard against thrashing (reversing a settled call, or treating a nit as a redesign mandate). The
heading *"One challenge pass, then settle"* → *"Rounds until a clean one, then settle"* is the one ruled
heading change (it trips the freeze by design). The M7 `CANON` lockstep was untouched — the realigned prose
sits outside that block, and `test_workflow.py` stays 38/38.

**Ruled — the always-on core's broken fallback command.** `claude/CLAUDE.md` offered
`python ~/.claude/workflow/workflow.py start "…"` as *"which still works."* Measured: PowerShell passes the
tilde through literally (`argv[1] = ~/.claude/…`), so it fails on this operator's platform — and the same
bundle's `start-task` skill says exactly that (*"`~` doesn't expand in PowerShell/cmd"*) and is the feature
built to replace it. Fixed to the `$HOME` form, and the bare `workflow.py reset` beside it too. **A caught
regression:** the first fix quoted the whole path (`"$HOME/.claude/workflow/workflow.py" start`), which
split the literal `workflow.py start` that `test_sync_bundle.py`'s check 12a asserts — the suite dropped to
46/47. Quoting only the variable (`"$HOME"/.claude/workflow/workflow.py start`) keeps the literal
contiguous *and* stays safe against a space in the home path. The instrument caught it before commit; back
to 47/47.

**Mechanical.** `METHODOLOGY.md`'s step table sent **Judgment** to `docs/DECISIONS.md`; the `RECIPE`
publishes it to `docs/OVERVIEW.md` status (`block_key: "judgment"`, `anchor_slug: "current-status"`), the
README's table already read *"OVERVIEW status"*, and OVERVIEW carries two `WF:judgment:*` blocks proving
it. Corrected. The *"Deployed as"* header omitted the `start-task` skill and `statusline_wf.py` — the
fourth site of an inventory omission already fixed in README and OVERVIEW; both named.

**The six-invariant restyle produced zero edits.** The cross-site invariant check passed its substantive
half: read side by side, each core invariant in `claude/CLAUDE.md` is a faithful compression of its
`METHODOLOGY.md` full-reference rule, and `METHODOLOGY.md`'s extra detail (R1's override asymmetry, R3's
dropped "avoid menus" note) adds nothing the core denies. Numbering and the `R1/R2/D2/P1/P2/T2` tags agree
at all three sites. Nothing to restyle — the framing-only ruling produced no discretionary change, exactly
as the pilot predicted.

**Left frozen, recorded.** `challenger.md`'s YAML `description` field carries a bare
`python workflow.py prepare <step>` — Row 1's species, but it is trigger/steer text whose wording affects
agent selection, so it stays frozen per the Need's tiering.

**Verified.** Banned words zero introduced · **23 machine assertions hold** · the M7 `CANON` block
byte-consistent across `rulebook.md` + `challenger.md`, no `You You` at the A2 splice · headings 15 → 15
in `METHODOLOGY.md` with exactly the one ruled rename · **`git diff` == `git diff -w`** (1 and 3 hunks —
zero pure reflow) · run-on unchanged (CLAUDE 10 → 10, METHODOLOGY 26 → 26) · **all twelve suites green,
275/275**.

### 2026-07-23 — Documentation clean-up: README, PLAYBOOK, CONTRIBUTING — batch 2a closed (task `83bec886`)

Wave 2, docs 4–6, and the end of **batch 2a**: all seven reader docs are done. **8 rows.** Audit in
`.workflow/audit-readme-playbook-contributing.md`.

**Ruled — the content/transport sentence names the four bundle directories.** README and CONTRIBUTING both
said *"Content lives in `claude/` (the methodology + skills)"*, understating a bundle whose `BUNDLE_DIRS`
are `skills, agents, hooks, workflow` — by each document's own content/transport split, the challenger
agent, the update hook and the whole workflow engine are content too. This was the row the staleness sweep
carried forward unruled; auditing README found its second site, so both moved together.

**Ruled — the roadmap stamp moves to v0.5.2 and names what shipped.** *"Done and deployed (v0.5.0)"* sat
in a document whose own opening line reads *"Current version **0.5.2**"*. Naming `/start-task` (0.5.1) and
the writing-style rules (0.5.2) is not new content: the README already documents both at length; only the
roadmap list never caught up.

**The mirror obligation, and a finding that cuts the other way.** README carries a summary of the RISKS
table, so this session's closes oblige it under P2 — rows 16 and 17 now read Resolved. But the mirror was
**ahead** of the register on two rows: README's #3 already said *"`status` readout **added**"* and its #15
already named the record's-identity milestone, while `RISKS.md` still said "planned" and "re-homed to M7".
Two of the four dispositions corrected in the register yesterday were already right in the README. The
summary was maintained; the source was not.

**Mechanical.** `nudge.py` was filed under `hooks/` in the repository-layout block though it ships in
`claude/workflow/` — and the README's own component map says so correctly forty lines earlier
(`claude/workflow/nudge.py`), so the block was wrong twice: wrong directory, and omitted from the right
one. The `start-task` skill was missing from all three places the README inventories the bundle.
`PLAYBOOK.md` pointed at `.workflow/draft-judgment.md` as evidence — a file `reset` deletes and git never
tracked, so the pointer dangles; the durable citation beside it (`DECISIONS.md` 2026-07-21) already holds
the evidence, which is the lesson that recipe set teaches.

**Verified correct, recorded so coverage is visible.** Every `PLAYBOOK.md` code pointer resolves —
`_bundle_files`, `_owns_root_entry`, `_definition_problems`, `_live_orphans`, `_git_status`,
`_live_status`, `_atomic_write_text`, `cmd_publish`, `_place_block`, `_wf_marker_in_fence`, and the
`test_workflow.py` checks S/S2/S3. README's doc map matches `ls docs` exactly; its `sync.py` and
`workflow.py` command tables match the registered verbs one for one.

**Flagged, still not filled** (the Need bans new content): CONTRIBUTING's "Common changes" list has no
entry for the workflow or `enable-workflow`.

**Verified.** Banned words zero introduced · 23 machine assertions hold · **headings and quoted spans
unchanged in all three documents** · **`git diff` == `git diff -w`** (7, 1 and 1 hunks — zero pure
reflow) · run-on unchanged in all three (README 41 → 41, CONTRIBUTING 1 → 1, PLAYBOOK 45 → 45) · **all
twelve suites green, 275/275**.

### 2026-07-23 — Documentation clean-up: `docs/RISKS.md` dispositions corrected (task `83bec886`)

Wave 2, doc 3 of 6. **7 rows.** Audit table in `.workflow/audit-risks.md`.

**A risk register ages differently from prose.** Its rows carry *forward promises* — "planned", "revisit at
M5", "re-homed to M7" — and four of those milestones have since passed. So the defects here were stale
**dispositions**, not stale descriptions, and in three cases the document already argued with itself:
#19's detail says outright *"**RISKS #3 still calls it 'planned'**"*, while #24 and #25 carry their M7
updates and #11/#16/#17 do not.

**Ruled — #16 and #17 marked Resolved**, following the convention #1/#2/#7/#8/#12 already use (Severity
stays; Status reads `Resolved (M#) — <what closed it>`; the detail keeps its "documented at M4" narration
and gains a dated close). Annotating in place was the alternative and was rejected: it makes the table
unscannable, since a reader would have to parse a sentence to learn whether a row is open. Leaving them
open was rejected because **#16 asserts something demonstrably false** — *"the machinery has never run its
own CLI against these real docs in place"* — while the blocks disproving it sit in this repo.

**#16 is closed, and this task is the proof.** M5's rooting fix plus M6's deploy made the in-place run
real: the deployed `workflow.py` published this task's own blocks — `WF:need:83bec886` into `OVERVIEW.md`,
`WF:design:83bec886` into `DECISIONS.md` — straight into the committed docs. The self-hosting gap the M4
Shipping challenger found is gone, and "proven on the real docs" no longer needs its exact-bytes caveat.

**#17 was fixed at M5 for exactly the predicted reason.** Both named writes now carry the D-9(iii) guard,
whose docstring names the hazard the risk predicted — a raw traceback *"which the platform MANGLES under a
hook"*.

**Mechanical.** #3's `sync.py status` shipped 2026-07-13 (`def status() -> int:`, registered as a
subcommand) — corrected in its Status cell, its detail, and #19's cross-reference. #11's "M5 tripwire"
condition **passed unmet**: M5's hooks are read-only and never write, so nothing can auto-fire `publish`;
the row stays open and inert, only its milestone reference expired. #15 went M7 → **M8** at M7's round-11
trim. #18's general half is already row **#32**, and neither pointed at the other. #9's closing clause
described a limit of the skip-warner as a pending M3 refinement; that observation is what killed the
piece, which was dropped at M5 and never built.

**A drifted citation, fixed.** #19 cited `sync.py:404` for the `status` verb; line 404 is
`_deregister_hook` and `status()` is at :677. Replaced with the verb name — a name survives an edit, a
line number does not. This is the failure mode the audit method already guards against by quoting
snippets instead of line numbers; it had already happened here.

**Verified.** Banned words zero introduced · 23 machine assertions hold · **headings unchanged** · quoted
spans: one *addition* (the docstring quoted above), **zero changed** — an earlier revision capitalized an
existing span by moving it sentence-initial and was restructured to keep it byte-identical ·
**`git diff` == `git diff -w`, 9 hunks each — zero pure reflow** · run-on 45 → 48, all in the added
closing paragraphs · suites **190/190**.

### 2026-07-23 — Documentation clean-up: `docs/OVERVIEW.md` framing corrected (task `83bec886`)

Wave 2, doc 2 of 6. **5 rows** — four in OVERVIEW, one against `docs/WORKFLOW.md`. Audit table in
`.workflow/audit-overview.md`; it dies with `reset`, so the rulings live here.

**The Need had already tiered this document, so the audit applied that split rather than reopening it:**
`OVERVIEW (top sections)` is evergreen, `OVERVIEW's "Current status"` is history, fact-only. The live
surface was therefore lines 1–35. The dated zone below swept **clean** — its stale-looking phrases
("`sync.py`'s MANIFEST doesn't ship `workflow/*`", "**not built yet**", "M1–M5 are done") are all
date-scoped and were true when written.

**Ruled — stage 5 reads `Done`, and stops citing a plan that lists nothing.** The Roadmap cell
contradicted itself in six words ("Building — **M1–M7 complete**") and closed by citing `docs/WORKFLOW.md`
for "later milestones remain" — a document whose build plan ends at M7 and now closes with "**Nothing left
open here.**" Keeping "Building" was the defensible alternative, since RISKS #15/#18 stand open and a
forced cold read is unbuilt; it was rejected because the self-contradiction is what a reader trips on
first. The cell now names what is actually open (RISKS #15/#18, a prospective M8) instead of pointing at
an empty list. **This staleness was one commit old:** `fa5f844` marked M5/M6/M7 passed and resolved
WORKFLOW's last open item, which is what made the citation false — the cross-document coupling the
consistency register exists to catch, caught by it.

**Ruled — "What it is" names the machinery and points onward.** The opening paragraph named 4 of the
bundle's 14 shipped files and omitted the entire six-step workflow machinery, the thing CHANGELOG 0.4.0
calls the headline shipment and this same file's Roadmap calls the active work. Full enumeration was
rejected: the same list would then live in two documents and drift, which is the defect class this task
exists to close. `ARCHITECTURE.md`'s Components section keeps the file-by-file inventory.

**Mechanical.** Stage 5 said the workflow was `deployed (v0.5.0)`; CHANGELOG **0.4.0 — 2026-07-17** is the
deployment ("The six-step adversarial workflow now ships and runs … deployed by `sync.py`") and 0.5.0 is
M7's harness honesty. Corrected to `v0.4.0`.

**Correcting the pilot audit.** `docs/WORKFLOW.md`'s **M3 row carried no `✓ PASSED` marker**, alone among
M1–M7. The pilot's Row 6 asserted "M1 through M4 each read `✓ PASSED (date)`" and so fixed only M5/M6/M7 —
that assertion was wrong about M3, and the gap survived `fa5f844`. A reader scanning the build plan for
pass markers still concluded one milestone was outstanding, which is the exact defect Row 6 set out to
close, left one row short. M3's own row records that it passed ("**proved all four proof items** on a
3-round toy-Need dogfood"). Marker added, matching its six siblings.

**Verified.** Banned words zero introduced · 23 machine assertions hold · **OVERVIEW's 6 headings and all
13 quoted spans unchanged** · every edit sits **above the `current-status` anchor**, so none of its 15
`WF:` markers or managed blocks was touched · **`git diff` == `git diff -w` on both files — zero pure
reflow** · run-on OVERVIEW 102 → 102, WORKFLOW 68 → 68 · suites `seed_docs` 17/17, `publish` 21/21,
`publish_modes` 52/52, `workflow` 38/38, `sync_bundle` 47/47, `skill_safety` 5/5, `scaffold_docs` 10/10 —
**190/190**.

### 2026-07-23 — Documentation clean-up: `docs/ARCHITECTURE.md` framing corrected (task `83bec886`)

Wave 2, doc 1 of 6, under the pilot's framing-only ruling. **11 rows, all ruled and applied.** The audit
table is in `.workflow/audit-architecture.md`; it dies with `reset`, so the rulings live here.

**What the audit found.** The evergreen top of the file — `## Components` / `## Contracts` / `## Stack` —
is **current and accurate**; one row (`claude/skills/` named `init-project-docs` alone, though `start-task`
has shipped since 0.5.1) was its only defect. The staleness sits almost entirely in the **M2 design
narrative**, which still described a machine that stopped existing at M5: `claude/agents/` "doesn't exist",
a `PreToolUse` skip-warner (never built — `grep` finds it nowhere in `claude/` or `sync.py`), a status line
"extending `statusline.py`" (M5 built `statusline_wf.py` beside it), a conductor "in the project's
`CLAUDE.md`" (M5 built `claude/workflow/conductor.md`, read through sentinels), and an isolation boundary
claiming "the real `~/.claude` is never touched" (M6 ships the machinery there). **The document contradicted
itself** on the skip-warner: its own M5 section, 250 lines lower, records the drop.

**The tier ruling — banner *and* inline past-tensing.** The doc supplies its own convention for a
superseded milestone record: the M3 subsection carries a `Superseded by "M4 …"` banner and is otherwise
left intact — a form the test suite asserts. The M2 narrative had no such banner. Banner-only was the
cheaper, precedent-exact option and was **rejected**: it defers the work to the reader, who must still work
out which claims it covers. That is tolerable for a feature note and not for a **safety** claim — a stale
isolation boundary tells a reader that a live risk (RISKS #19, `install` hot-swapping a running
`workflow.py`) does not exist. So the banner went in, mirroring M3's form, **and** the six false
present-tense claims were past-tensed to read as what M2 designed against what M5/M6 built.

**Two headings changed, both ruled** (a heading edit trips the freeze by design, so neither is silent): the
section heading stopped at "M4 completing the step set" and was stamped `2026-07-14`, a day *earlier* than
the last event it introduces; the M4 subsection heading said "building at Step 4" over a body reading
"Built + hardened at Step 4 (2026-07-15)". M5/M6 were deliberately **not** added to the section heading —
they are sibling `##` sections, not part of it.

**Published blocks are hand-correctable.** Two rows sit inside prose the publish engine *wrote*. `publish`
is gated on the step being current with a fresh receipt, and the marker is at `implementation`, so a
re-publish was never available: the choice was hand-edit or leave permanently wrong. Both were corrected.
M6's closing "**Doc debt, flagged not hidden**" bullet promised a fix that had already landed — a standing
flag pointing at a defect that no longer exists teaches the next auditor to distrust the flags that are
still real. M5's "outside `MANIFEST`" is a *live* claim naming a constant M6 deleted; "outside the bundle
definition" keeps the claim and drops the corpse.

**Verified.** Banned words zero introduced · 23 machine assertions hold · quoted spans unchanged (three
*added* — the section names the banner quotes, matching M3's form) · headings 26 → 26 with exactly the two
ruled renames · **`git diff` == `git diff -w`, 12 hunks each, so zero pure reflow** · suites
`seed_docs` 17/17, `publish` 21/21, `publish_modes` 52/52, `workflow` 38/38, `sync_bundle` 47/47,
`skill_safety` 5/5 — **180/180**. Run-on 76 → 83: the +7 is entirely in prose *added* by these rows,
written in the doc's established banner-and-bullet idiom, which the proxy scores as run-on wherever it
appears (the M3 banner being mirrored scores the same). No pre-existing sentence was touched outside the
11 rows.

**Flagged, not filled** (the Need bans new content): `## Components` lists `install` / `capture` /
`status` and omits `update` and the `enable-*` / `disable-*` verbs. Incomplete, not false.

### 2026-07-23 — Documentation clean-up: version fix shipped, pilot ruled (task `83bec886`)

Implementation Phases 0–3. Logged in the turn the rulings closed (P1); `.workflow/` holds the working
tables and `reset` deletes them, so the rulings live here.

**Phase 1 — Job 1 proved.** `claude/METHODOLOGY.md` headered `0.5.1` while `VERSION` read `0.5.2`, so
check 14d failed on a real doc bug and 14a on its own stale literal. Both fixed; 14a updated as the
deliberate per-release anchor its line 244 declares it to be, never de-armed. **The suite went 45/47 →
47/47, all twelve suites green** — the Need's red→green signal, met exactly. Commit `d6d28a3` on `main`;
the workflow step records went to `main` separately (`c3ed10a`) because they document decisions already
made and stay true whether or not the style pass merges. Branched `docs-cleanup` off the green `main`.

**Phase 0 — two findings that shaped everything after.** The frozen-literal inventory was derived by
scanning 18 code files against the 18 documents. Defining "machine-asserted" as mere co-occurrence
returned 176 rows led by `workflow`, `decision` and `operator` — engine step names that are also
ordinary English — so that definition was rejected as unreadable and replaced by one that reads the
actual assertion sites. The result: **five of the eleven edited documents are asserted by nothing**
(README, WORKFLOW, CONTRIBUTING, PLAYBOOK, RISKS have zero code references), while **`OVERVIEW.md` and
`ARCHITECTURE.md` hold every editable `WF:` sentinel** — the two files where a careless edit breaks the
publish engine rather than merely reading badly. Fold (b) resolved: **not vacuous.** 102 quoted-span
candidates survive in edited files. **Operator ruled: freeze all 102 as a superset** — over-collecting
costs review noise on the few spans that legitimately change; under-collecting drops a real quotation
silently.

**Sequencing changed by ruling.** The Design audited all eleven files before the pilot; the Architecture
let the pilot shrink the plan. Auditing everything first would spend the cost before the decision that
could cut it, so the operator ruled **pilot-first**: audit and edit `docs/WORKFLOW.md` alone, then size
the rest against what it actually found.

**Phase 3 — the pilot, and ten ruled rows.** `docs/WORKFLOW.md` still called itself "a design spec, **not
yet built**" while the machinery it describes has shipped since 0.4.0 and was running the very task
auditing it. Rows 2, 3, 4 and 8 all descended from that one premise. Ruled and applied: the doc is **the
spec the build followed**; the opening status block is **refreshed rather than frozen** — the history
freeze protects entries that *record* events, and this one claimed a present state that the document's own
build plan refuted four screens later; M5, M6 and M7 gain the `✓ PASSED` markers M1–M4 already carried;
the bundle-directory count moves from three to four to match `sync.py`'s `BUNDLE_DIRS` (the code,
ARCHITECTURE, CONTRIBUTING and README already agreed — WORKFLOW alone was wrong); bundle-vs-plugin moves
from "still open" to resolved, with the reason recorded; Step 4's attacker team is described as **designed
and still unbuilt**, since `implementation` has no challenge recipe at all; and the `/`-commands bullet
re-leads with its decision instead of the word "Open" it had already answered.

**Phase 3's real result — the plan shrank.** The pilot was built to be able to fail, and it did something
better than confirm: **the discretionary style pass produced zero edits.** Run-on went 67 → 68, and the +1
is prose added for the corrected status block. All 42 flagged evergreen sentences read as one idea each,
with em-dashes doing parenthetical work rather than gluing clauses. The single banned-word hit was a **false
positive** — "the fact that reshaped the whole task" is a noun plus a relative clause, not the filler
phrase — so the evergreen docs carry **zero** genuine banned words and the tripwire is purely a regression
guard. **Operator ruled: the remaining six reader docs get a framing-only pass**, dropping the plan's
largest cost item on measured evidence.

**Verification.** 23 machine assertions hold; headings unchanged; all 21 quoted spans in the pilot doc
unchanged; **`git diff` and `git diff -w` are identical, so no hunk vanishes under `-w`** — zero pure
reflow; zero banned words introduced; `test_seed_docs` 17/17, `test_sync_bundle` 47/47, `test_workflow`
38/38, `test_skill_safety` 5/5.

**One instrument bug, caught and fixed.** The M7 anchor checks were written against raw text while the
suite compares through `_norm()`, and the shipped anchors are line-wrapped — so the first run reported two
failures on files the green suite proves intact. An instrument that cries wolf on a healthy tree is worse
than no instrument.

### 2026-07-22 — Documentation clean-up: Architecture settled (task `83bec886`)

The *structure* for the three-job pass, settled over five challenge rounds (blocking findings ran
6 → 8 → 4 → 5 → 3). Recorded here by hand rather than published: the step writes no `ARCHITECTURE.md`
section, and this log is what survives `workflow.py reset`. Logged in the turn the step closed (P1).

**What the step settles.** Six working artifacts — the frozen-literal inventory, the framing-audit table,
the cross-doc consistency register, the run-on probe and its figures, the ordered edit batches (2a reader
docs / 2b payload), and the terminal review package. Three tests every edit passes: *may these bytes
change?* (byte-dependence freezes; meaning-dependence permits style-only change), *how much latitude?*
(full style pass on reader docs, necessary-edits-only on payload), and *who rules it?* (the Need's tiers,
with any cross-site object ruled and swept across all sites). A verification floor whose sharpest
instrument is now an operation rather than a name: `git diff` compared against `git diff
--ignore-all-space`, where a hunk that vanishes under `-w` is pure rewrap and must be justified or
reverted, while a surviving hunk carries real word changes and goes to meaning review.

**Operator rulings.**
- **The full-core reach lives in the framing audit, not in the terminal challenger.** `rulebook.md:11-14`
  bars a reviewer from treating the operator's core as "the thing under judgement," and the runtime
  injects the deployed pre-edit core ahead of any bundle — so handing it the post-edit core would leave it
  holding two identically-titled versions. The audit reads the full text of every steering file instead.
- **`docs/OPERATOR.md` frozen this task, deferred.** It *is* the challenge bundle's warm source
  (`claude/workflow/workflow.py:188`), so editing it mid-task moves the terminal reviewer's own context.
  Stated cost: every challenge, including the terminal review, runs warm on a file this pass never audits.
- **Root `CLAUDE.md` frozen this task, deferred.** The runtime injects the project's `CLAUDE.md` ahead of
  every bundle straight from the working tree — the one steering path no `install` freeze reaches.
- **Both freezes have a written exit:** the follow-on edits them while no workflow task is open, so no
  bundle is assembled and neither file can mutate a reviewer's context.
- **Job 2 keeps its full style pass** over the 7 reader docs, against a challenge that it is the plan's
  dominant cost serving its weakest-proven job.
- **The 21 rules keep their wording; the six invariants are restyled to them.** The rules are the
  measuring stick, so freezing them keeps the bar identical for the builder, every challenger, and the
  deployed core (which `install` pins at the pre-edit version all task). The invariants are prose the
  stick measures, so they are cleaned across all three sites with normative meaning untouched — an
  explicit exception to the Design's necessary-edits-only latitude on payload.
- **No `PLAYBOOK` harvest and no `ARCHITECTURE.md` section.** The Need bans new documentation content
  except the workflow's own dated task entries, and a repo-local contract would reach one project.

**Two rulings were reversed by later evidence, which is the loop working.** "Edit `OPERATOR.md` after the
review" fell once the record showed the file's documented errors were caught by challengers, not by
re-reading it; "publish a short `ARCHITECTURE.md` section" fell once the scope ban and the never-ships
reach of `docs/` were weighed.

**Owned ceilings.** Inventory and framing-discovery completeness are best-effort and backstopped by review,
never by a gate. Job-2 quality has no failable signal — the probe found zero pre-existing banned words, so
the live check is only the zero-introduced tripwire. The `rulebook.md`/`challenger.md` collision is
recorded rather than solved: the terminal reviewer judges a change to its own doctrine while running the
old one, so its verdict there is a full one but its position is compromised. The two frozen files get no
clean-up this task.

**The step closed on a recorded `advance --force`.** Round 5's three blocking findings were folded, which
staled the receipt; the operator consciously overrode the gate rather than spend a sixth round. The
marker carries the override, so the bypass is on the record and not silent.

<!-- WF:design:83bec886:start -->
### 2026-07-22 — Documentation clean-up: Design settled (task `83bec886`)

The *how* for the three-job pass, settled over ten challenge rounds; the operator ruled each open call and
accepted the design.

**The phased plan.** Commit 1 — the version/test fix (`METHODOLOGY` header and `test_sync_bundle` 14a to
`0.5.2`) — lands on `main` first, greening it fast. The doc pass runs on a `docs-cleanup` branch, split by
blast radius: commit 2a (reader docs), commit 2b (payload + self-governing). Between them: settle any
rule-wording (measuring-stick-first, recorded when ruled); a framing fact-audit; a pilot on one reader doc
to calibrate latitude; the full pass low-blast-first, with per-file checkpoints on the high-blast files;
verification (suite + regression greps + a final challenger over the whole diff); then merge and reset.

**Key rulings (operator).**
- **Fact-audit the payload, don't restyle it.** A probe showed the payload files (core `CLAUDE.md`,
  `METHODOLOGY`, `rulebook`, `challenger`) already read ~0 banned words, so style-editing the always-loaded
  core is near-zero benefit at the sharpest behavioral risk. The core and `METHODOLOGY` join the framing
  fact-audit; the high-blast files get only necessary edits (version, ruled framings, measuring-stick
  wording, the M7 `judgement`→`judgment`) — no discretionary style pass. This refines the Need's "copyedit
  rules too" on the probe evidence: effort where value is, not risk where it isn't.
- **No Job-2 quality instrument.** With the docs already clean of fashionable words, no count can measure
  prose quality; Job 2's quality is judgment (pilot + operator review + final challenger). Kept as cheap
  signals: a banned-word regression tripwire and a per-doc run-on before/after report (evidence that
  density work happened, not a gate).
- **Blast-radius commit split; a feature branch; batch the framings; pilot one reader doc first.**
- **Job 3 stays in this one pass** — a split was tabled and defended down (the framing audit shares the
  docs' close read; the commit split already isolates the risk).

**Owned ceilings (accepted, not hidden).** Job-2 *sufficiency* has no failable gate — it is judgment, and
the run-on report evidences activity, not correctness. Framing-discovery completeness is best-effort — a
framing never noticed produces no diff, so the operator review and challenger cannot catch it; the
mitigation is a final challenger that **cold-reads the full core**, not only the diff. Edits to the
core/rulebook/challenger get no behavioral test — only a semantic old→new read under the stable deployed
rules. Verbatim quotes and prose-only code identifiers rest on a presence/integrity grep plus the human
read. The "deployed reviewer" needs only to stay *unchanging* during the task (it does — no `install`
mid-task), not to match repo HEAD, so no HEAD-match check is required.

**Deferred to Shipping:** whether the payload-prose pass warrants a `0.5.3` bump.
<!-- WF:design:83bec886:end -->

### 2026-07-21 — Writing-style rules in the always-on core

**What changed.** Appended a 21-rule writing-style block (Strunk & White-derived — active voice,
positive form, concrete language, omit needless words, no filler openers, no fashionable words;
multilingual, English + Italian) plus a one-line precedence guard to `claude/CLAUDE.md`. The core
loads every session and the harness injects it into every spawned subagent, so builder and challenger
now both write under the rules. `VERSION` 0.5.1 → 0.5.2; `CHANGELOG` updated; operator rulings
recorded in `OPERATOR.md`; new hazard `RISKS.md` #33.

**Why the core, and why lean (R2).** The operator wanted the style applied "every session and every
project, without forgetting the rest of the workflow." Only the always-on core reaches every agent —
`METHODOLOGY.md` is on-demand and never injected into a subagent — so the operative rules had to live
in the core. The core stays lean on purpose: a bloated always-on context steers *worse*, thinning
attention on the six invariants, the exact thing the operator asked to protect.

**Dropped — the reference layer.** A `METHODOLOGY.md` copy of the operator's full Strunk & White
extraction was built during the workflow, then cut: nothing triggers a read of it (the main model will
not open a five-part extraction; subagents never receive it), and it concentrates copyright exposure.
The 21 rules meet the goal alone.

**"Verbatim" = install-exactly, revisable later.** The operator's "copy verbatim" governs entry
(byte-for-byte, no paraphrase), not permanence. The block stays revisable like any rule, which keeps
the living-hypothesis net real — the round-2 challenge caught the earlier draft claiming both at once.

**Honest bar (T2).** Installed, deployed, inherited; a subagent probe confirmed an exact token
survives beside the style rules; a sample paragraph obeys them. The system does **not** claim prose
objectively improved — that is an accepted, unmeasured steer the operator watches over time, not an
auto-detected signal. Scope A: the challenger follows the rules but does not grade prose; Option B
(enforcement) stays available if the steer proves weak.

**Process.** Settled over three adversarial rounds, dogfooded in-repo. Round 1: the challenger was
handed a summary, not the rules. Round 2: a verbatim-vs-revisable contradiction and an unstated global
scope. Round 3: an overclaimed "ceiling" and a proof testing installation, not benefit. Each folded
before shipping. Not committed — the commit is the operator's to approve.

### 2026-07-21 — `/start-task` chat command for the workflow bootstrap

**What changed.** Added a human-owned **`/start-task "<goal>"`** slash command (a new user skill,
`claude/skills/start-task/SKILL.md`) so a workflow task starts from Claude's chat instead of typing the
deployed `python ~/.claude/workflow/workflow.py start "…"` path (long, and `~` doesn't expand in
PowerShell/cmd). In one motion it scaffolds any missing standard docs, runs the bootstrap in Claude's own
shell, and opens the Need step — surveying existing code first in an already-built repo, drafting from
scratch in an empty one. It ships automatically (`skills/` is already a `BUNDLE_DIRS` entry) and is
**manual-only** (`disable-model-invocation`), so the flow stays agent-driven and only the bootstrap is
ever typed — resolving the long-open `/start-task` question in `docs/WORKFLOW.md`.

**Why these shapes (R2).** *Skills format, not legacy `commands/`* — `skills/` already ships, so no
`sync.py` change, and it's consistent with `init-project-docs`. *Prompt-driven, not a pre-executed
`!`command* — the bootstrap must branch (git repo? docs present? existing code?) and quote the goal
safely, which a fixed shell line can't; it also runs in Claude's POSIX Bash tool, so one file works on
every OS. *Built directly, not through the six-step workflow* — one orchestrating skill wiring existing
pieces (operator's call).

**The integration gap it surfaced, and the fix.** The workflow's `publish` engine (`_place_block`)
**refuses** a doc lacking its seeded `<!-- WF:anchor:<slug> -->` comment, but `init-project-docs`'
skeletons never seeded them (this repo's own anchors were hand-placed during M3/M4). So a freshly
scaffolded repo would start the workflow, then refuse the first publish — "the docs write themselves"
would fail. Fixed by seeding the three anchors (current-status / decisions-log / architecture-sections)
in `init-project-docs`' OVERVIEW / DECISIONS / ARCHITECTURE skeletons (that skill 0.2.0 → 0.3.0), the
natural home for the standard-doc contract; the anchors are invisible HTML comments, harmless to a
non-workflow project. `/start-task` also heals an older anchor-less scaffold by adding the missing
anchors before starting.

**Proof (T2).** A new `tests/workflow/test_scaffold_docs.py` (sibling of `test_seed_docs.py`) lifts the
three skeletons from the skill and simulates each doc's first publish via `_place_block` — all accept,
each block lands under its anchor, and a stripped-anchor negative control is refused. Full suite: 11
files, 270 checks, green. Version 0.5.0 → 0.5.1. **Model-mediated caveat:** the command's body runs via
the model (scaffold + start + conduct), so a misread half-initializes — a *visible* gap, not a false
green (RISKS #9's class). Live `/start-task` confirmation is the operator's, after `sync.py install` + a
Claude Code restart.

**Fix (same day).** First live invocation crashed: Claude Code runs any inline exclaim-backtick command
(or a fenced exclaim block) in a skill body at load time — even inside an HTML comment — and the skill's
own maintainer comment held the literal example it was describing, so every `/start-task` errored before
doing anything. Rephrased it in prose; added `tests/workflow/test_skill_safety.py`, which fails on any
such trigger in a shipped skill — the static guard that stands in for the live slash-command invocation
the suite can't run. Lesson (P3): never put the literal exclaim-backtick form in skill text; describe it.

### 2026-07-21 — README rewritten as a self-contained guide (consumers + developers)

**What changed.** Rewrote the root `README.md` (193 → ~375 lines) into a fully self-contained document:
why / what / how, both command sets (`sync.py` + `workflow.py`), an architecture overview with **two
Mermaid diagrams** (the deploy/transport flow + the six-step loop), the **full 32-risk register inline**,
the roadmap, and a complete **developer** half. Three operator shape-decisions (R2): **fully
self-contained** (accepting the `docs/`-duplication + sync cost over a lean link-map), **Mermaid**
diagrams (GitHub-rendered; angle-bracket labels avoided so HTML-label mode doesn't drop them), and the
**full weak-points list inline**. Preserved the prior setup / commands / Windows-Store content.

**Also (P2).** Completed the `RISKS.md` summary table — it stopped at #26 while its Detail section
carried #27–#32, a self-inconsistency I introduced at M7 Shipping (the exact "same claim out of sync
across a doc" class M7 removes). **Flagged, not fixed:** `docs/WORKFLOW.md` is stale (status header
2026-07-15; still describes M7 as the *planned* milestone, not the trimmed honesty one that shipped) — a
larger follow-up.

**Note.** `README.md` + `docs/` are repo docs, not the `claude/` payload — committed, not deployed.
Further README refinements expected (operator).

### 2026-07-21 — M7 Shipping built: the honest harness ships (0.5.0); deploy is the terminal action

**What's built (Shipping's hand-written half — no auto-doc).** Settled over **two Shipping challenge
rounds**. Round 1 found no blocker but caught **two instances of M7's own defect class in the ship plan
itself**: the VERSION lockstep was guarded by a hand-count that was *already wrong* (said "five sites",
listed four) with **no test of cross-file version consistency**, and the rollback was labelled "shown" while
only *described* — an overclaim in the anti-overclaim milestone. Both folded (round 2), plus a `git status`
pre-flight blind to git-ignored scratch, a cwd-sensitive `reset`, a backwards rollback order, and a
payload-only version scope.

**The build.** VERSION **0.4.0 → 0.5.0** across all sites (`VERSION`, `CLAUDE.md`×2, `METHODOLOGY.md`,
`CHANGELOG`), plus a **cross-file version-consistency test** (`test_sync_bundle` 14c/14d) — the R-1
cross-file-equality discipline applied to the version string, so a *partial* bump now **fails the suite**
instead of shipping inconsistent (guarding the exact class round 1 caught). CHANGELOG 0.5.0 entry; **RISKS
#27–#32** (added-instruction reassured-not-proven, runtime two-faces, bounded review, post-deploy/cross-repo
live check + the mid-session-injection method finding, R-4 + warm-drift deferrals) and fixes to the stale
forward-refs in **#24** (re-deferred past M7) and **#25** (M7 edited the interior → walk-faithful pre-flight,
not `git status`); a **PLAYBOOK** recipe (*don't let your own verdict overclaim its evidence — a fail-only
probe reassures but can't confirm*); a `docs/` version sweep (one current-state fix at `OVERVIEW.md:33`, the
rest historical).

**Proof (T2).** Full suite **258 → 260** (the +2 are the consistency checks). **Walk-faithful pre-flight
clean:** zero git-ignored files and zero scratch artifacts under `claude/` — the install walk would ship
exactly the intended payload.

**The terminal action (separate operator go).** Confirm the root (cwd-safe, the environment persists a
stray `cd`) → `reset` (ends the task) → `sync.py install` — which **lifts the 0.4.0 pin** and deploys the
honest text to `~/.claude` (every repo). Rollback: the operator's daily `git checkout 63984a2 -- claude/` +
re-`install`. Then the **live-after-close** check (owner: operator, first post-`reset` task; a decoy
re-probe needs a fresh session). Committed as a checkpoint **before** the deploy so the rollback has a clean
commit to return to.

**Deployed (2026-07-21, verified).** `reset` cleared the task; `sync.py install` shipped 13 files (13
backed up as `*.20260721-124549.bak`, 1 junk skipped, 0 missing). Verified live: the deployed
`rulebook.md`/`challenger.md` now carry the honest block (the old over-claims are grep-absent),
`workflow.py` has no `context_hash`/`global_habits`, and `~/.claude/VERSION` is `0.5.0`. **The 0.4.0 pin is
lifted; M7 is complete.** Still owed (owner: operator): the live-after-close check on the first post-`reset`
task — `prepare`/`record` behave with no `context_hash`, the `global_habits` retire holds, and a
fresh-session decoy re-probe. A Claude Code restart picks up the new core.

### 2026-07-21 — M7 Judgment settled: GO on honest ground (four rounds; the harness caught itself)

**What settled.** M7-as-implemented meets its trimmed Need — **GO**. Settled over **four adversarial
Judgment rounds** and advanced by a **recorded override** (`advance --force`): the round-4 honest reframe
was folded after the round-3 record, staling the receipt, and the operator chose to skip a fifth round.
(Auto-publish to OVERVIEW status was therefore blocked — `publish` has no `--force` — so this DECISIONS
entry is the settlement's durable home, as with Design/Architecture. The full verdict lives in
`.workflow/draft-judgment.md`.)

**The verdict rests on two separately-judged claims.** (1) **Deleting the four false strings is
unconditionally justified** (the lie is gone, verified by absence tests — no efficacy evidence needed).
(2) The **added instruction** (injected core = cold standard; injected memory held for warm) is the
**necessary content of the honest replacement** — you cannot delete *"the bundle is all you get"* and say
nothing, since the challenger *does* receive injected context — and its cold-discipline is **reassured but
not proven**: a **conscious acceptance** (R12-M4), not a measured result.

**The four rounds — and why the loop earned its keep.** R1: four evidence gaps folded (the Axis-2
replacement prose actually read against "reads true"). R2: a blocker — the central claim had no *confirming*
signal — triggered a **rule-8 experiment** (n=3 neutral challengers, reframed rulebook, a decisive fact
delivered via the **real runtime memory-index injection**, cold-pass **physically enforced**, exercising
this repo's own leak-path fact *"plugins can't deliver the always-on core"* against a record silent on it —
**none imported it into cold**). R3 then **caught the round-3 verdict overclaiming that experiment**
("resolved by measurement"): a pass is what the *old false* text already produced 16/16, the run had no
control/failing arm, and its only distinguishing evidence was self-report. **That overclaim was M7's own
defect — the harness overclaiming its own evidence — committed in M7's own Judgment and caught by M7's own
challenger.** R4 folded the honest correction: the experiment is a **more-rigorous fail-only smoke test that
did not fire** (reassuring, and it tested the live leak-path + found that mid-session `MEMORY.md` edits don't
reach subagents) — **not proof**, as the Design always held.

**Other evidence.** Suite **250 → 258** green (new R-1 presence/equality/absence + seam + `context_hash`
checks — *presence, not efficacy*); sweeps clean (zero live traces in the payload); the mandatory **seam
eyeball** performed and attested; `OPERATOR.md`'s platform claims independently checked against the measured
injection facts; **`draft-need.md` reconciled** to the trimmed scope — a RISKS #15 slip (a correction that
lived only in the published Need block, not the draft the next challenger reads) that the Judgment itself
caught.

**Consciously cleared (rule 4), → RISKS at Shipping.** **B1**: added-instruction discipline is
reassured-not-proven (direction-b "use core as standard" untested, its worst case — a stale pinned core as
authority — live in *this* repo; evidence is a proxy agent, effective n=3, cold-arm only). **C1**: the only
live-runtime check is post-`reset`, so the changed `challenger.md` deploys everywhere before any probe and
the probe covers only this repo — **imminent, not theoretical** (2–3 repos/day). **Scope honesty:** the
Need's problem #2 (warm-drift unreported) gets only the `context_hash` deletion — the drift problem is
deferred, so M7 **half-meets** its originally-stated Need, by conscious design.

**Next — Shipping:** hand-write RISKS / PLAYBOOK / CHANGELOG (record B1 + C1 + the method finding), bump
VERSION, then `reset` + `sync.py install` — which lifts the 0.4.0 pin and deploys the honest text.

### 2026-07-21 — M7 Implementation complete: the honest core ships (change-map executed)

**What changed.** Executed the settled change-map (`.workflow/draft-architecture.md`), E→A→B→C→D,
editing shipped text only (no new component): R-1 canonical block at `rulebook.md`/`challenger.md`
(+ rule-6 / :27 clause-fixes), asserted normalized-equal across the two shipped copies; Axis-2
docstring + WORKFLOW.md de-staled; the orphan `context_hash` receipt field deleted; `OPERATOR.md`'s
two false platform claims corrected (operator-authored); `global_habits` **fully retired** (9
`workflow.py` sites → zero live traces, `.gitignore` now `*`); 3 R-1 tests + seam + context_hash-absence
added, `test_rooting` R2/R7 reworked.

**Decisions in-flight** (operator-approved): the context_hash-absence test is **behavioral** (asserts a
live receipt lacks the field, so it is comment-robust); the pre-existing `test_rooting` R2-stderr failure
(a Windows 8.3 short-name mismatch, failing identically at HEAD `63984a2`) fixed by comparing the
**resolved** path; the M7 **Need block was pre-trim** (it described the round-11-deferred R-2 warm-drift +
R-4 as shipped) → a scope-note caveat was added and the proof bar reconciled to the trimmed scope.

**Proof (T2), re-verified fresh at seal.** Full suite **258/258** across 10 files (was 250 — the growth is
the new checks). Sweeps clean: the `context_hash` / `global_habits` / "deferred to M4" classes survive only
in historical LEAVEs (`docs/` Need + records) and the test guards — **zero in the shipped `claude/` payload**.
`workflow.py` imports and runs. The **deployed** `workflow.py` stayed **0.4.0** the whole run (RISKS #19) —
verified: the deployed `rulebook.md`/`challenger.md` still carry the OLD over-claim, so no `install` leaked
the edits; the honest text goes live only at Shipping.

**Advanced** implementation→judgment via `advance --force` — Implementation is the RECIPE's deferred
exception (no prose challenge, so it earns no receipt), so the gate is overridden on the record.

### 2026-07-20 — M7 Architecture settled: the file-level change-map (four adversarial rounds)

**What settled.** M7's Architecture — the WHERE for the settled Design — is a **file-level change-map** (no new
component: M7 edits shipped text, deletes one receipt field, retires one warm slot, adds tests). It settled after
**four adversarial challenge rounds**, converging when round 4 returned **no blocking** and confirmed the mechanism
sound. Advanced by a **recorded override** (`advance --force`): round 4's completeness/consistency corrections were
folded after recording, staling the receipt, and the operator chose not to run a 5th round. The full change-map —
every file, line, and disposition — lives in `.workflow/draft-architecture.md`; no `ARCHITECTURE.md` section was
auto-published because M7 adds no new architecture (its `ARCHITECTURE.md` edits are doc-sync, done at Implementation).

**The rounds sharpened completeness, not mechanism** — each caught the *same class*, a narrow site named and the
surrounding unit missed, which is M7's own theme turned on its own change-map:
- **R-1 tests** moved from raw byte-matching to a **`_norm`-based** comparison (strip `**` / `> ` / collapse
  whitespace), after round 2 showed byte-identity is infeasible across a `> `-blockquote (`rulebook.md`) and a prose
  site (`challenger.md`), and round 1's single-line rule was reflow-brittle. Three tests (presence / equality /
  absence) + an **A2-seam guard** (round 4), with the absence set widened to all four deleted strings across both files.
- **`global_habits` retire** grew from the Design's 3 sites → 8 (survey) → 9 (round 2) → **full retire** incl. the
  `.gitignore`/`reset` plumbing, its doc-sync, and a `test_rooting.py` R2/R7 **rework** — round 3 caught that the
  plumbing's comments are falsified by the cut and that the round-2 "~no test churn" claim was wrong (`test_rooting.py`
  asserts the `.gitignore` bytes). A repo-wide `global[ _-]?habits` sweep replaced the self-contradictory "zero hits"
  bar with "only the enumerated historical LEAVEs survive" (parity with the `context_hash` sweep).
- A **by-file index** (round 4) was added so per-file completeness is checkable at a glance and the two same-line
  collisions (`ARCHITECTURE.md:238`, `OPERATOR.md:21`) are visible — the organizational fix for the class of miss.

**Two operator decisions (R2), on corrected costs.**
1. **Full retire `global_habits`** (not the lighter "clean the dead code") — confirmed against the *corrected* cost
   after round 3 surfaced the missed `test_rooting.py` churn: the file existed *for* the warm slot, R-3 retires the
   slot, so its git/reset special-casing is infrastructure for a deleted feature.
2. **Normalized equality supersedes the Design's byte-identical (R12-M2)** — consciously cleared (rule 4) because
   byte-identity across a blockquote + prose site is infeasible; normalized equality preserves the anti-drift intent.
   The Design record (`draft-design.md` R12-M2) is annotated to match; this bullet is the DECISIONS-side forward-note.

**Standing constraint.** The deployed `workflow.py` stays 0.4.0 for the whole run; `install` only after `reset`
(RISKS #19). All R-1/R-2/R-3 edits land at Implementation next.

### 2026-07-20 — M7 Design settled: the challenge harness's own honesty (the honesty core)

**What settled.** M7's Design — the HOW for Need `WF:need:b86710c6` — settled after **twelve adversarial challenge
rounds** (`fd31b8bd…` … `bd9f1db5…`), converging when the first round on the *trimmed* design returned no blocking
finding and re-proved the inherited Need call (honesty over a bundle split). Settled by a **recorded override**:
`publish` was blocked by a stale receipt (round 12's fidelity refinements were folded after recording), and the
operator chose to skip a 13th validation round — so this entry is hand-written and Design was advanced with
`advance --force`. The full round-by-round record lives in `.workflow/draft-design.md`.

**Scope, after the round-11 trim.** M7 ships its **honesty core** and defers the speculative guards:

- **R-1 — de-overclaim the challenger-facing text, on two axes.** *Axis 1* (the challenger-facing lie): a single
  **canonical block**, asserted **byte-identical** at `rulebook.md:8` and `challenger.md:8`, with consistent
  clause-fixes at rule 6 and `challenger.md:27`. The block tells the challenger it starts isolated (no main chat,
  none of the builder's private reasoning — that isolation is its fresh eyes), judges the cold section on its own
  written record, holds **all** injected operator memory (habits, preferences, **or facts**) for the warm pass,
  applies the methodology **core** / project instructions *as the standard it measures against — not more evidence,
  not the thing under judgement*, and takes its **attack rules from the bundle, not anything injected**. It is
  presence-guarded, so it asserts nothing about the runtime. *Axis 2* (developer-facing "a force is deferred/coming"
  staleness): the `cmd_prepare` docstring, `WORKFLOW.md:399-404`, `ARCHITECTURE.md:238`, grep-swept for completeness.
- **R-3 — correct `OPERATOR.md` (operator-authored) + retire `global_habits`.** The false platform claims (a
  challenger "inherits none of the memory"; "global habits live in `~/.claude` memory" — no such store exists) are
  corrected in the operator's own words, **independently checked against the measured injection facts** (neutral
  probe n=2 + filesystem). The redundant `global_habits` warm slot is retired (`warm_sources = ["operator"]`); its
  detail channel folds into `OPERATOR.md`.
- **R-2 — reduced to the `context_hash` cleanup.** Delete the orphan `context_hash` receipt field — unreproducible
  (it hashed a bundle containing the random canary) and reader-less. No warm-drift detection.
- **Deferred (→ RISKS).** Warm-source drift detection (every design so far fires on the common response-edit →
  alarm fatigue) and R-4's wrong-copy warning (missed the Need's own common case, undogfoodable, aimed away from the
  operator's real cwd-drift instability).

**Why the trim (the decisive arc).** Rounds 6–11 showed R-4 and R-2's warm-drift — kept at round 8 for completeness
— were the source of nearly every finding, and round 11 showed each is **defective, not merely thin**: R-4 fails its
own Need (a whole task from one non-deployed copy stays silent) and cannot be dogfooded; R-2 backfires on the natural
edit-then-`record` order (drift on every response-edit → alarm fatigue). Trimmed both to the solid, dogfoodable core.

**Proof bar (T2).** R-1: a bounded closed set of owned surfaces + three mechanical tests — **presence**,
**cross-file equality**, and **absence of the known-deleted strings** (a closed, finite regression guard, expressly
*not* the forbidden open blacklist) — plus a bounded semantic review and a **fail-only** decoy smoke test. R-2:
`context_hash` written nowhere, gates unaffected. R-3: reads-true + operator-authored + probe-checked platform facts.
Deferred hazards, the reframe's (unproven-but-fail-detectable) discipline, and the methodology-repo self-reference
are recorded as honest limitations.

**Standing constraint.** The *deployed* `workflow.py` stays at 0.4.0 for the whole run; no `install` until after
`reset` closes the task (RISKS #19).

### 2026-07-20 — Doc-sync: corrected stale repo-navigation docs (post-M6)

Housekeeping, no code change — the navigation docs had lagged the M6 (v0.4.0) transport switch and
mis-stated git tracking.
- **Root `CLAUDE.md`:** the "add a payload file to `MANIFEST`" section was stale — M6 retired the
  per-file `MANIFEST` for the `BUNDLE_DIRS`/`BUNDLE_ROOT_FILES` filesystem walk. Rewritten to the real
  model (drop into a named dir → auto-ships; a new loose root file → `BUNDLE_ROOT_FILES`, else it's a
  stray that halts install). Also fixed the false claim that `docs/` is gitignored — only the root
  `CLAUDE.md` is (2026-07-05); `docs/` is tracked. Completed the docs map (`WORKFLOW.md`, `OPERATOR.md`
  were missing).
- **`OVERVIEW.md` roadmap table:** rows 4–5 still said "v0.3.3 / M1–M4 passed / M6–M7 remain"; updated to
  **M1–M6 complete, deployed v0.4.0, M7 (harness honesty) in progress (Need settled)**. The prose
  current-status below the table was already current — only the table lagged.

Root `CLAUDE.md` is gitignored, so its correction is local-only; the `OVERVIEW.md` / `DECISIONS.md`
edits commit.

<!-- WF:design:b9a87ab6:start -->
### 2026-07-17 — M6 Design: transport & packaging (the HOW)

Settles how `sync.py` deploys the bundle once the per-file `MANIFEST` is retired (Need: task
`b9a87ab6`). The bundle becomes a **named whitelist whose contents are walked from disk** — no git
on the install/capture path.

- **Ship set = a filesystem walk of a named whitelist.** Two small, stable lists: `BUNDLE_DIRS`
  (`skills/ agents/ hooks/ workflow/`, shipped wholesale) and `BUNDLE_ROOT_FILES` (the six loose
  root files). A file dropped into a named dir ships because the walk finds it — closing RISKS #8
  without per-file enumeration. This is a whitelist end-to-end (honouring "whitelist, never
  blacklist"): nothing un-named ships.
- **git-as-source was explored and rejected.** Deriving the set from `git ls-files` was tried and
  hardened over several rounds, then dropped: once the directory whitelist was restored it bought
  nothing for RISKS #8, while it required a git checkout, broke the edit→`install`-to-test loop for
  brand-new files (they'd need `git add` first), and coupled the whole coverage model to git. The
  filesystem walk is simpler, git-free, and consistent with the orphan walk. (Plain-copy install
  therefore still works; only `update`'s `git pull` needs a checkout.)
- **Coverage is three-set, ignore-beats-ship, and fails loud — but the two directions differ.**
  Everything under `claude/` is *shipped* / *ignored junk* (a small curated `IGNORE`) / *neither*.
  An **over-inclusion** (a stray, undeclared top-level entry) **halts install and deploys nothing**
  (fail-closed — a present-but-unclassified file makes "what ships" ambiguous; stop and classify it).
  An **under-inclusion** (a named entry absent from disk) does *not* halt — install ships the covered
  files, reports the missing ones, and exits non-zero (the Need's floor is a non-zero exit; halting is
  reserved for the ambiguous/stray case, and this keeps the gate-time and copy-time responses to a
  missing file consistent).
- **`capture` pulls back only the repo's ship set; live-only files are reported, never pulled.** That
  stops a repo-side deletion from resurrecting into the source of truth. A live orphan is *information*
  (a lingering file), not an error — reported at exit 0, so a routine `capture; commit; push` isn't
  tripped by benign leftovers. Two inherent orphan blind spots are accepted and documented: a lingering
  *root* file and a *wholly-retired directory* can't be flagged without history we don't keep.
- **Additive, and non-invasive.** No prune/delete on the target; no change to `workflow.py`,
  `settings.json`, or the activation model, so repo↔deployed drift stays zero for the milestone. Every
  verb prints its resolved roots as line one (cwd-audit habit) and propagates a non-zero exit to the
  shell on any anomaly. `VERSION` → 0.4.0; the shipped core (`CLAUDE.md`/`METHODOLOGY.md`) gains the
  workflow trigger + loop, and the repo's own deploy docs are corrected the same turn.
- **Accepted cost (personal use).** With git cut, a *gitignored* file placed inside a named dir would
  ship (the walk doesn't consult git). Low blast radius on one's own `~/.claude`; flagged as the first
  thing the deferred **sharing** milestone must revisit, where blast radius grows.
<!-- WF:design:b9a87ab6:end -->

### 2026-07-16 — Workflow machinery M5: Steps 4–6 (Implementation, Judgment, Shipping) — the control layer is LIVE + COMPLETE

**M5 is done and deployed.** The control layer — a workflow-aware status line (`wf:<step>:<state>`) and a
`UserPromptSubmit`/`SessionStart` nudge, plus the D-2 rooting fix that makes them possible — is installed in
this machine's `~/.claude` and proven live.

**Implementation (Step 4, the exception step).** Built as four checkpoint blocks, each cleared by a full
five-hat attacker team (fidelity / bugs / verify / simplify / security): (1) the D-2 rooting refactor of
`workflow.py` + D-10; (2) the two hooks (`statusline.py` `render()` split, `statusline_wf.py`, `nudge.py`,
conductor sentinels); (3) the `sync.py` D-8 wiring; (4) the `.wf-sandbox` delete. 205 checks green (was 124).
Closed with `advance --force` (no receipt — the exception step earns none), run with the shipped code from the
sandbox as a bonus live rooting proof.

**Judgment (Step 5).** Held the build against the Need's own 11-item proof bar rather than the test count, and
that reframed the finish: the proof bar is a *live* bar, and 7 of its 11 items were gated on the install (both
signals firing AND honored in a real session, inertness by a live control, latency re-measured,
installed/used/reversible). Verdict — the code half proven, the live half is Shipping's mandate — published to
`OVERVIEW.md` (`WF:judgment:796664b9`); advanced on a human override (the independent challenger consciously
skipped, the build already cleared by 15 attacker passes).

**Shipping (Step 6, the no-publish exception).** Deployed by a deliberate, backed-up, reversible act: `sync.py
install` (6 new machinery files + the `statusline.py` refactor; everything else backed up) then `sync.py
enable-workflow all` (nudge on `SessionStart` *alongside* the preserved `check_version` + on `UserPromptSubmit`;
status line swapped to the wf renderer). The live proof then discharged all 11 items: a fire-probe of the
deployed scripts (execute, whitelist holds, inert → silent); latency re-measured (plain 55 ms baseline; wf
+7–16 ms — recorded, not gated); a real restarted session where both signals rendered on screen and the nudge
oriented a fresh context-free Claude (it even caught that the demo's draft was a hollow placeholder); breakage
sized (corrupt marker → `wf:ERR` + a "broken" notice, exit 0, the prompt proceeds); and a reversibility
round-trip on the real `settings.json` (`disable-workflow` reverts + keeps `check_version`, `enable-workflow`
restores).

**What shipped vs. what was scoped.** TWO ambient pieces, not the Need's original three — the `PreToolUse`
skip-warner was dropped at Design (D-6) on measured evidence that no channel puts a reason on screen at the
moment of a permission decision, and re-homed to M7. **New accepted risks:** RISKS #20–24 (unbounded walk-up;
non-atomic settings write; no `.gitignore` self-heal; nudge-state lost-update; the deploy not advertising its
own off-switch — the last found in the live proof). **PLAYBOOK:** "Tell 'green' from 'done'." The live proof is
what turned an under-scoped "deploy + push" handoff into the step that gathered the real evidence.

### 2026-07-16 — Workflow machinery M5: Step 3 (Architecture) settled — the control layer, structured

**Settled after six challenge rounds** (blocking 2 → 3 → 1 → 1 → 1 → **clean**), each with a fresh
independent challenger. The full architecture is published to `ARCHITECTURE.md` under
`WF:arch:control-layer`; this logs the decision and the human rulings.

**Two probes the Design owed came back first, both answered by measurement** (throwaway project, live
`~/.claude` untouched): `SessionStart` **fires and delivers** on the `compact` matcher (D-7 rests on
this), and project hooks **merge** with user hooks across every scope (D-1's one-global-install cannot
be silently disabled). `CLAUDE_CONFIG_DIR` is real-but-undocumented, which let the user boundary be
tested safely.

**What the rounds bought, concretely:** the status-line renderer would have died on a cross-directory
import (wrong bundle folder); a round-1 "tidy-up" removed a stat-before-import safety guard and round 2
caught the regression; D-8's mandated `enable_statusline` change had no home, so a new-box re-run would
silently wipe the `wf:` segment; the test suite drives the CLI as a **subprocess** that, un-aimed after
the rooting change, would `reset` the *repo's own* live marker and drafts (fixed by `cwd=TMP`); and the
nudge's broken-branch fail-loud routed through the dead module's writer, silently discarding its own
warning (fixed by making the broken branch stdlib-only and terminal).

**Human rulings (2026-07-16):** the resolved root prints to **STDERR** (test-clean, still visible — it
is the operator's own mis-root guard); and the **six corrections owed to the Need's draft are applied
now**, ahead of Implementation, so the challenge bundle reads an accurate Need (RISKS #15).

**Held the growth line** the Design broke: 272 → 442 lines across six rounds, all homing real missing
structure, none re-arguing settled decisions. **Step 4 (Implementation) next**; sandbox dogfood; live
`~/.claude` untouched; not committed.

<!-- WF:design:796664b9:start -->
### 2026-07-15 — Workflow machinery M5: Step 2 (Design) settled — the control layer, decided

**Settled after eleven challenger rounds** (blocking: 4 → 3 → 1 → 2 → 1 → 2 → 0 → 1 → 1 → 1 → **clean**).
The Need's eight open questions are answered, plus the four §5.7 items it handed Design. **M5 now ships two
ambient pieces, not three** — the skip-warner does not survive its own evidence (below), which is the Need's
own pre-authorized outcome rather than a scope cut of convenience.

**The milestone's real product is a measured map of what the platform actually does**, built in a throwaway
project with real dialogs, each hook logging its own firing so "never ran" is always distinguishable from
"ran and was ignored". Everything that reaches a human **in time** lives on `UserPromptSubmit`; everything
on `PreToolUse` is silent or too late. Specifically: `systemMessage` **renders on `UserPromptSubmit` and
not on `PreToolUse`** — it is universal in *processing*, not in *rendering*, which no documentation says;
`permissionDecisionReason` never reaches the human at all (it reaches *Claude*, as the tool-error body — so
M2's generic dialog was the platform, not M2's bug); `additionalContext` reaches Claude **before it acts**
on prompt-submit and only after the attempt on `PreToolUse`; and `permissionDecision: "ask"` **is** honored
and overrides a permission allow-list (proven by control: hook removed → the write succeeded; hook emitting
`"ask"` → it did not). `$CLAUDE_PROJECT_DIR` reaches a **status line** (undocumented) but **not the Bash
tool** (measured absent) — and the env var and stdin disagree on slash direction, same directory, same
invocation.

**The decisions.** **D-1** one global install in `~/.claude` (copy drift is what `sync.py` exists to
prevent; `statusLine` is a single value so a per-project line cannot coexist with his). **D-2** the Need's
"line 40 is `__file__`-rooted" is only half the diagnosis — **one name was doing two jobs**: `BUNDLE`
(script + rulebook, correctly `__file__`-relative) and `PROJECT` (`.workflow/` + docs, never). `PROJECT` is
**handed in where the platform hands it, found where it does not**; one normalizer, because of the slash
split. **D-2a** the CLI is handed nothing, so it walks up — for the marker on every verb, for `.git` on
`start` — and **every verb prints the root it resolved**; `Path.cwd()` is rejected because the model types
these verbs through a Bash tool **whose cwd persists between calls**, so no human `cd` is needed to poison
it. **D-3** `root` is a parameter with a default, never a mutable global. **D-4** a separate
`statusline_wf.py` the setting points at — *not* code inside `statusline.py`, because `statusline.py` is in
MANIFEST and `settings.json` is not, and that asymmetry is exactly why `enable-*` is safe; under the
alternative `disable-workflow` had no mechanism at all (`install` reverts a live edit; `capture` would
promote "turn this off" into a commit on every machine). **D-5** one nudge script on two events, quiet rule
scoped to `UserPromptSubmit`, `SessionStart(startup|resume|clear|compact)` always injecting — because a
compaction destroys the model that was told while changing nothing a message-hash is computed from.
**D-7** the conductor rides the nudge, extracted by the same sentinel mechanism `publish` already uses.
**D-8** `sync.py` ships six named files; **`enable_hook` and `enable_statusline` are opposite idioms**
(append-and-identity-match vs. bare assignment) and mirroring the wrong one onto `hooks.SessionStart` would
silently delete `check_version.py`. **D-9** §5.7's ruling: Claude's blindness to a dead hook is **accepted**
— the system is not blind, only the model is, and the honest floor never routes through hooks, so a dead
hook loses a *warning*, never a *truth signal*. **D-10** all task state lives in a self-ignoring
`.workflow/` (drafts move there from `docs/`), so `git add -A` is safe in every repo by construction rather
than by a rule in this one.

**D-6 — the skip-warner does not ship, on four measured grounds.** It cannot explain itself at the moment of
decision (across a *complete* enumeration of the three events that reach that moment — including
`PermissionRequest`, which fires *"when a permission dialog appears"* and carries no human-facing field at
all; it appears nowhere in the Need's survey, because nobody looked). A generic pause is the failure mode
§5.3 names, and the allow-list shows it is *this operator's*: 24 reflex approvals including a wildcard for
arbitrary Python. It **cannot be proven to work** — `Write` prompts here with no hook installed, so the bar
passes on a do-nothing implementation and §8.3's control prompts in both arms. And the evidence for its
fallback came from an **unthrottled** nudge firing on the requesting prompt — the regime D-5 abolishes.
What survives is the mechanism that demonstrably worked: with no hook able to block it, the nudge alone made
the model decline the write and explain why. Re-homed to **M7** with the `"ask"` finding preserved.

**The lesson worth keeping: a blacklist of forbidden routes is unmaintainable by construction.** Three times
this Design enumerated "the ways a hook can block", and three times the list was short — `"ask"`, then
`decision: "block"` (live on the exact event our hook registers), then **`continue: false`**, universal,
outranking every field the list did name, sitting two rows above `systemMessage` in the very table the
Design quotes for `systemMessage`. Each fix repaired the instance and the class walked one row over. The
contract is now a **whitelist** — the hook emits `systemMessage` and `additionalContext` and nothing else,
any other key is a bug — which is complete by construction, checkable in one assertion, and immune to
routes the platform adds later.

**What the rounds bought, concretely:** a gitignore carve-out that provably staged nothing (git will not
re-include a file whose parent *directory* is excluded — the trailing-slash form fails **silently**); an
`enable-statusline` rule that would have no-opped after its first run, defeating the command's whole
recorded purpose on a machine whose Anaconda interpreter moves; the `check_version.py` deletion above; and
`.wf-sandbox/` exposed as **live**, holding a rival marker for this very task — which `__file__`-rooting had
made inert and D-2a's walk-up would have made *findable*.

**Owed, recorded rather than discovered:** two probes before Implementation (what `SessionStart` delivers on
`compact` — D-7 rests on it; and whether project hooks merge or replace, whose dangerous direction would
silently disable the whole layer); **six corrections to the Need's own draft**, including must-not #1's
mechanism, which names a route M5 can no longer reach. **Known false in the settled draft (round 11, minor):**
D-10 justifies its carve-out partly on `reset` deleting `global-habits.md` — `cmd_reset` unlinks four named
paths and never touches it. The decision stands on its other ground; the sentence does not.

**Step 3 (Architecture) next.** Sandbox dogfood; live `~/.claude` untouched; not committed.
<!-- WF:design:796664b9:end -->

### 2026-07-15 — Workflow machinery M5: Step 1 (Need) settled — the control layer, scoped

**Scope, human-sliced.** Build the three ambient pieces **and** solve the rooting problem properly, then
**install it** — rather than prove them in a sandbox shape that hides the difficulty. The operator has stated
this workflow will run on his machine and travel to his others through GitHub, so *"built but never deployed"*
is not an acceptable end state. The Need itself is published in OVERVIEW (2026-07-15); this entry carries what
the Need deliberately does not: the platform reading, the rulings, the risk movement, and the process failure
that cost most of nine rounds.

**The rooting problem is the milestone, not a detail inside it.** `workflow.py` line 40 —
`ROOT = Path(__file__).resolve().parent` — hangs every path off the script's own folder. **Why it stayed
invisible until now:** M3 and M4 ran in a single sandbox folder where script, docs and state sat together, so
`__file__`-rooting was *accidentally* correct; the control layer is the first thing that cannot live in that
shape, because a status line and a hook are handed a project and must serve it from somewhere else. RISKS #16
recorded this at M4 as a self-hosting inconvenience — M5 finds it is the load-bearing blocker. Reproduced live
twice: by import probe (standing in the real repo root, the marker resolved to `claude/workflow/.workflow/`),
and again inside a real hook prototype that read the project path out of its payload correctly and then emitted
nothing, because the import ignored it.

**Three human rulings, recorded so nobody re-opens them by guessing.**
1. **Latency at the ~100 ms scale is not a design constraint.** Put the real numbers to the operator — a
   globally-installed hook costs **~140 ms per prompt and per file write in every repo**, including repos with
   no task open — and the ruling was *"why should I fucking care about losing 0.1 seconds? I can work in as many
   repositories as I like."* Now in `OPERATOR.md`. Inertness stays non-negotiable **as a behaviour** (no marker,
   no sound); its *cost* is accepted. This removes the pressure that made "do project hooks merge with user
   hooks?" look decisive, and points Design at the simple answer — one global install, which also keeps his
   existing status line.
2. **Precision is capped at ~10 ms.** *"If we have to argue about milliseconds let's just not be precise."* The
   measurement noise was always wider than the digits being argued over.
3. **Keep the skip-warner, and he must learn *why* before he answers.** Which channel carries the reason is
   empirical, not ruled — Design probes it. An honest fail is an allowed outcome.

**The document's own worst failure: an absolute nobody asked for.** An earlier draft demanded that inertness
*"feel exactly like plain Claude Code — non-negotiable"*, discovered that unmeetable (a hook must start a
process to learn there is no marker), and then defended it across rounds with **three separate wrong latency
budgets** — one invented below the bare-interpreter floor, one inferred by arithmetic instead of measured, one
subtracting rows with different baselines. All three existed to defend a requirement **the operator never
stated**. Inventing an absolute nobody requested is how a Need manufactures its own crisis; the ruling struck it
entirely.

**Platform contracts are quoted, not summarised — because a summary was wrong twice, both times on exactly the
load-bearing claim.** A research subagent reported that `additionalContext` is a top-level field and the
`hookSpecificOutput` wrapper was "incorrect" (the wrapper **is** required — this is precisely the silently-inert
nudge M2's smoke-test caught, so trusting it would have rebuilt the identical bug), and that project settings
*replace* user hooks (**the docs never say** whether hooks merge or replace — and that fabricated certainty had
already been used to eliminate a design option). So §2 of the Need splits every contract into **QUOTE** (the
doc's words) / **GLOSS** (the inference that gets spent downstream) / **NOT SETTLED**. Three facts each decide a
requirement:
- **Exit 2 is not the only way to block.** `permissionDecision: "deny"` blocks the tool call and is delivered as
  JSON **on exit 0**, one word from `"ask"` in the same enum. So "never hard-block" is **two** commitments, not
  one: never exit 2 **and** never emit `deny`. Stating only the first would guard the invariant against the one
  route we were never going to take while the reachable route sat unmentioned inside its own quote.
- **A non-zero exit and JSON output are mutually exclusive** (*"JSON output is only processed on exit 0"*). One
  invocation cannot both raise the human's transcript notice (needs non-zero) and tell Claude (needs JSON).
- **`systemMessage`** — *"Warning message shown to the user"* — is a universal field emitted on exit 0 **beside**
  `additionalContext`. One invocation, both audiences. It is what makes "never leave Claude thinking a broken
  hook passed" reachable at all, and it is the most promising candidate for the skip-warner's reason.

**Risk movement.** **New: #18** — the canary proves the challenge bundle was *read*, not that it was *fresh*;
found live inside this very step's harness. **#15 reproduced live, and the gate held** — folding challenge-forced
corrections into the draft (the honest path) flipped the receipt stale, `publish` refused, and rounds 8 and 9
existed *because the machinery demanded them*, not by choice. The cheap path (fix only the entry) would have been
silent. #15 stays **out of M5** and needs re-homing: it landed here by date, not subject. M5's honest effect on it
is a narrow tilt the **wrong** way — the nudge makes the honest path's owed round arrive sooner, while the cheap
path stays exactly as invisible as today.

**The process failure, recorded because the record is the only place it gets caught next time.** The Need
converged 7 → 8 → 5 → 4 → 5 → 3 → 1 → 3 → **0**. Nine rounds is the story, and the cause was the builder's, not
the challenger's: **every round added text** — rationale for the fix, the history of the finding, a paragraph of
self-criticism about the previous round — and that new text was never challenged, so it became the next round's
attack surface. The builder was manufacturing findings and reading each one as proof the process worked. Cutting
six rounds of narration dropped the draft ~15% and took findings from five to one. **A revision should usually be
shorter than what it replaced;** history belongs in this log, at settle — not in the artifact under challenge.
The challenger's own best finding names the second half: *"every fix has been applied exactly where the
challenger pointed, and never to the class the challenger named"* — a rule about glosses added, then applied to
**1 of 6** bullets while the header claimed it ran on all of them. **Fix the class, not the instance, and sweep
by search rather than by memory.**

**An open thread the operator raised, not closed here: the `/`-command ban is over-broad, and the record only
half-defends it.** *"Eventually, we could bring the `/` command back if it solves ambiguity or makes the tool
better."* He is right. The ground rule read *"Automatic, never typed `/` commands"* — but **`start` is already a
typed command**, the deliberate human-owned bootstrap the M2 Need settled on purpose. The rationale ("things must
fire on their own, because remembering is what fails") defends banning `/` for **driving the flow**; it says
nothing about the **bootstrap**, and a `/start-task` command would be strictly better than typing `python
claude/workflow/workflow.py start "…"` while violating nothing that rationale protects. The M2 record already
carried the narrow wording (*"drive the flow with typed `/` commands"*, OVERVIEW 2026-07-13), so the ground rule
was simply out of sync with what was decided. **Narrowed to what the record defends; the bootstrap question is
not answered here.** His criterion is **usefulness** (*"we might accept `/` commands if we find them useful"*) —
which is **empirical, and therefore not decidable yet**: nobody has typed the long form on real work, because
nothing is deployed. So it gets a test and a home rather than a "maybe": **decided at M5's Judgment step**, the
first point where real-use evidence exists (M5 ends installed and used). An open question with no test and no
decision point is a wish — the same standard the Need applies to its own closing conditions.

### 2026-07-15 — Workflow machinery M4: Step 6 (Shipping) settled — M4 complete
The last step. Ran **by hand** (M4's `shipping` row exists now, but M4's earlier steps left no `draft-*.md`
files for `prior_settled` to bundle, so a machinery-assembled bundle would have been *thinner* than the real
record — the honest choice was to hand the challenger the real code and docs). The bundle was still assembled
faithfully: the real `rulebook.md` as the framing header and the attack angles pulled **out of
`RECIPE["shipping"]`** rather than paraphrased.

**The challenge: no BLOCKING findings.** The challenger verified rather than accepted — it re-ran the suite
itself (124/124 on 3.12.7), read `sync.py`'s MANIFEST, and checked the diff stats against the claim. Three
MATERIAL findings, all true, all now closed:
1. **The self-hosting gap → RISKS #16.** `ROOT` is the script's folder, so the machinery cannot run its own CLI
   against this repo's `docs/` in place; every live proof ran on sandbox *copies*, and `test_seed_docs.py`
   exercises the pure `_place_block` engine, not `cmd_publish`. Recorded precisely, including *why* coverage is
   still equivalent (the copies were byte-identical, and every doc-specific behaviour is determined by those
   bytes). "Proven on the real docs" now honestly reads "proven on their exact bytes".
2. **The rollback was reasoned, not shown → demonstrated.** Stashed the entire M4 tree: the pre-M4 script still
   parses, the tree is clean, and all three docs show **0 anchors** — confirming the anchors are M4-introduced
   and a revert removes them cleanly. Restored; 124/124 still green after the round-trip.
3. **The evidence trail is ephemeral → harvested into PLAYBOOK.** The smoke-test tally lives only as prose from
   a temp sandbox — and M2/M3 have the same gap ("preserved in the session scratchpad" is not preservation).
   Human call: put the durable value where a future session will look — a PLAYBOOK recipe ("prove a
   model-dependent system with a live smoke-test"), since the load-bearing findings are already locked by checks
   S/S2/S3 and RISKS #15. The tally is colour; the tests are the evidence.
Two MINOR findings folded as **RISKS #17** (`cmd_prepare`'s bundle write and `_save_marker` raise a raw
traceback instead of a clean refusal) — accepted, because they fail **loud**, never silently green: no receipt,
no doc touched, honest floor intact. It is polish, not correctness; M5 revisits it under hooks.

**The harvested lesson (PLAYBOOK).** *The live smoke-test is what pays — budget for it every milestone.* M2's
caught the inert-nudge bug; M4's caught two more against a 121-check green suite. The reason is structural: a
scripted actor exercises the paths you already imagined; a live one reads its whole environment and finds the
ones you did not. Corollary, earned the hard way: **verify every fix with a control** — M4's first fix-check was
a false green because an unrelated `reset` had already removed the file under test.

**M4 is complete.** Six steps, five of them challenged (Implementation by its attacker team instead). Shipped:
the publish engine + four rows + **124 checks** + the synced record. **Not deployed** — `sync.py`'s MANIFEST
does not ship `workflow/*` (RISKS #8, M6), so M4 has zero live blast radius. **M5 (hooks + status line) next**,
inheriting RISKS #15 and #17.

### 2026-07-15 — Workflow machinery M4: Step 5 (Judgment) settled — live smoke-test passed, 2 real findings
Discharged the one item Judgment left owed: the M4 dogfood had proven the chain with a **scripted** challenger,
so "dogfooded end-to-end" only meant the deterministic half. Ran the **live** smoke-test — four real spawned
Sonnet challengers, one per new row — in an isolated sandbox seeded with **copies of the real docs**. Live
`~/.claude` and the real `docs/` untouched; **not committed.**

**Bar (set before the run) — all five met.** (1) The challenger is genuinely spawned, reads the bundle off disk,
and is handed *only* the file path — no canary, no restated instructions, since the design's claim (A-1) is that
the rulebook and the two-pass order ride *inside* the one file it reads. (2) The canary survives a real model:
**4/4 echoed it verbatim**, each round's token fresh, the prior round's absent. (3) **All four new rows ran
live** — design → DECISIONS (log), architecture → ARCHITECTURE (section, both `--new` and `--update`), judgment
→ OVERVIEW (log, shared anchor), shipping (record-only). (4) Every publish was **surgical**: stripping the
blocks back out reproduced all three originals **byte-for-byte**, no newline flips. (5) **Twelve real refusals**
observed. design/architecture/judgment each advanced through the gate **without `--force`**, on receipts earned
by real challengers; both no-publish exceptions refused correctly.

**Why it was worth running: two real findings 121 deterministic checks could not reach.** A scripted challenger
does only what it is told; a live one reads its whole environment.
- **L2 (fixed).** `prepare` never cleared the *previous* round's `challenge.md`. Since the challenger is told to
  **write** that path, it reads what is already there — two live challengers did, then fed the prior round's
  findings back as "cross-round corroboration": contamination reported as independent confirmation. Not a
  receipt hole (a stale result echoes the old canary and `record` rejects it) but a **context-integrity** one
  that undermines "a fresh challenger each step". It is the exact mirror of CB1's leftover-**entry** bug, one
  file over. *Fix:* `prepare` clears `CHALLENGE` fail-closed, placed **after** every validation check so a
  refused prepare has no side effect. Proven live **with a control** — the committed pre-M4 script reproduces
  the bug on the same sequence. Checks S/S2/S3 added; suite **124/124** on 3.12.7.
- **L1 (documented, not fixed — RISKS #15).** Later steps challenge a record that lacks every earlier
  correction: `prior_settled` feeds challengers the **drafts**, while challenge-forced corrections land in the
  **entry**; and folding a correction back into a draft flips its receipt stale, so `publish` refuses. The flow
  therefore *steers* corrections into the one channel no later challenger ever sees. Observed live: the Judgment
  challenger correctly reported that Architecture's correction "isn't written anywhere in the settled
  Architecture I was handed". **Not a code bug** — resolving it means deciding what `prior_settled` should feed,
  which reopens a settled Design/Architecture decision, so it is carried to **M5** rather than patched inside
  M4's Implementation step. Human call: *fix L2 now, document L1.*

**Judgment verdict: GO.** The Need's bar is met on every item and the owed live item is discharged. The
machinery's honest floor held under live conditions — including refusing *me* twelve times.

### 2026-07-15 — Workflow machinery M4 (complete the step set): Step 4 (Implementation) settled
Built the M4 publish subsystem in four tested blocks, then hardened it with a full adversarial red-team — **by
hand** (Implementation has no challenger row; it is the deferred exception). Sandbox only; live `~/.claude`
untouched; **not committed.**

**Built (Blocks A–D).** (A) The data-driven **publish engine** — one `_place_block(doc, block_key, scope,
anchor_slug, placement, body)` core with both-ends-identity markers, seeded per-location anchors, and the
`0/0 → insert · 1/1 → replace · else → refuse` fail-closed guard; the old key-only `cmd_publish` retired.
(B) The **four review rows** as data (design → DECISIONS/log; architecture → ARCHITECTURE/section, `block_key`
`arch`; judgment → OVERVIEW/log sharing Need's anchor; shipping = **no publish half**); `implementation` has no
row; the challenge-context half is a structurally-shared frozen contract. (C) **Test migration** to M4 (the 44
M3 checks migrated + expanded to **121** on 3.12.7, across `test_workflow`/`test_flow`/`test_publish`/
`test_publish_modes`/`test_seed_docs`). (D)
**Seeded the real docs** (OVERVIEW/DECISIONS/ARCHITECTURE anchors; ARCHITECTURE's `## Workflow machinery` body
wrapped once as section `workflow-machinery`; the M3 subsection marked superseded) + `*.md text eol=lf`.

**Red-team — the Step-4 team of attackers plus four convergence rounds.** Block A's team caught three blocking
defects (an **ungated publish** that wrote unvouched prose; a fence **silent-overwrite**; an unbounded
`append_section` scan). A fresh three-attacker team (correctness / fidelity / test-adequacy) then four focused
convergence rounds — all on Sonnet, reading the real code/docs — caught **eight more, every one real and
reproduced**: the published **ENTRY was not tied to the receipt** (a stale, or cross-`--section`, entry could
publish — closed by clearing the entry at `record` before the receipt, and consuming it at `publish` before the
write, both fail-closed, so every publish needs a fresh entry); a test **false-green** (publish was never tested
against a *stale* receipt); and the code-fence fail-closed guard (RISKS #12) defeated **five** distinct ways —
` ``` `-only, mismatched delimiters, an invalid backtick info-string, bare-CR line endings, and over-broad
whitespace-stripping. Each was fixed; the guard's fence rules were **cross-validated against the CommonMark reference
parser during round 4 of the red-team** (the committed tests are stdlib-only, hand-written to the
spec's fence rules — there is no reference-parser dependency in the repo) and pinned by ten checks
(A19–A19i). **Eleven blocking defects total, all fixed** — direct evidence for Judgment that
the adversarial loop earns its cost (a single review pass would have shipped the fence fail-open and the
cross-scope entry publish).

**Human calls settled (R2).** CB1 (entry-not-tied-to-receipt) → **cheap guard + document** (not a stronger
mechanical tie); the **reference-validated fence state machine accepted** (over simplifying to refuse-if-any-fence);
the drafted-prose file **renamed** `overview-entry.md → publish-entry.md`; the ARCHITECTURE M3 subsection **marked
superseded**, its milestone text kept.

**Proof (T2).** Every mode proven byte-level on *fixtures matching the real docs' structure* (LF + CRLF,
cross-task no-clobber, shared-anchor interleave, fail-closed on malformed/fenced/bare-CR input); all four review
rows exercised end-to-end through the CLI; the *actual committed* docs proven valid publish targets **read-only**
by a committed test (`tests/workflow/test_seed_docs.py` — `_place_block` simulated in memory, byte-identity
asserted). **121/121 on 3.12.7** (5 suites).

**Amendment to the settled Need's proof (consciously cleared, rule 3).** The "44 existing checks stay green"
clause is renegotiated to match what happened: the 29 verb-lifecycle + flow checks carried forward (two flow
assertions updated for the new marker format); the 15 M3 publish checks tested the *retired* M3 sentinel format
and were **rewritten/retired**, not kept; the suite migrated to 121 (adding the mode + seed-docs suites).
Coverage rose; no stated bar is silently unmet.

**A caveat written into the record (rule 6).** "Dogfooded end-to-end" for the four new rows means the
**deterministic chain** only — the suite scripts the challenger's canary echo; it does not spawn a real
challenger. Unlike M3's Need row (a live Sonnet challenger, three rounds), the new rows have **not** had a live
real-challenger smoke-test; one against at least one new row is **owed** before treating this on par with M3
(the M2→M3 discharge pattern).

Residuals documented: RISKS #10 (mixed-newline, now LF-pinned), #11 (no compare-and-swap → M5), #13 (entry vs
draft), #14 (`--update` wrong-slug). A new PLAYBOOK recipe captures the doc-seeding method. **Next: Step 5
(Judgment).**

### 2026-07-14 — Workflow machinery M4 (complete the step set): Step 3 (Architecture) settled
Ran M4's Architecture step **by hand** (fresh challenger, **two rounds**, grep-verified against the REAL
`cmd_publish`, tests, and docs; converged 3+3 blocking/material → clean). The internal structure for the
settled one-engine design:

1. **Engine factoring (A1'):** one `_place_block(doc, block_key, scope, anchor_slug, placement, body)` core
   owns identity-match + the `0/0|1/1|else` fail-closed guard + replace; the ONLY branch is insert position —
   `prepend` (log, after the anchor, newest-first) vs `append_section` (section, after the last
   `WF:<block_key>:*` end-marker following the anchor — **stable order, sections never reorder**). A thin
   `cmd_publish` reads the RECIPE and dispatches; the old key-only publish body is **retired**.
2. **Schema + section safety (B/B1'):** publish half `{mode, doc_target, block_key, anchor_slug}`;
   `mode:log`→(scope=task_id, prepend), `mode:section`→(scope=section-slug, append_section). The architecture
   step's `block_key` is **`arch`** (not "architecture"). Section writes require `--section <slug>` + explicit
   `--new` (0 existing) / `--update` (1 existing) → fail-closed on count mismatch. Residual (typo to a
   *different existing* slug on `--update`) accepted as **human-diff-gated** (→ RISKS), not a registry.
3. **Grammar + full RISKS #12 (C):** both-ends `(key,scope)` markers, column-0 whole-line; anchors
   `WF:anchor:<slug>`, `findall`+count == 1 else fail-closed; the entry-content guard is **key-agnostic**
   (rejects ANY column-0 WF marker line — closes RISKS #12's second half) **and** the fence carve-out
   (a same-scope fenced marker → count 2 → refuse). Both halves delivered.
4. **Seeding + placements (D):** manual one-time seed (documented in PLAYBOOK); concrete anchors — OVERVIEW
   `current-status` under `## Current status`; DECISIONS `decisions-log` under the intro blockquote (no `##`
   heading exists); ARCHITECTURE `architecture-sections` under `## Workflow machinery`, its existing body
   wrapped once as section `workflow-machinery`.
5. **Migration (E):** **no real-doc migration** (only the sandbox holds old-format markers); re-express the
   five rows (shipping = none).
6. **Tests (F):** rewrite ~11/15 `test_publish.py` checks + both helpers, **retire #14** (heading-prefix —
   that mechanism is gone), fix `test_flow.py` 2/4, add `test_publish_modes.py` (log-accumulate cross-task;
   section append/replace; `--new`/`--update`; the guards; LF+CRLF) — byte-level, fixtures from real bytes.

**Minors → Implementation:** make the entry-guard's column-0 qualifier explicit; require exactly one of
`--new`/`--update`; fence-guard the `append_section` scan; state the honest test count. **Next: Step 4
(Implementation)** — build in blocks, each red-teamed by the Step-4 team of attackers, dogfooding each row
through the machinery (proof #4). Sandbox/by-hand; **not committed**.

### 2026-07-14 — Workflow machinery M4 (complete the step set): Step 2 (Design) settled
Ran M4's Design step **by hand** — its `design` row does not exist yet (that is what M4 builds; the
machinery dogfood resumes per-row at Implementation). A **fresh** challenger attacked the options over
**three rounds** against the REAL `cmd_publish` and target docs, breaking three of four first-draft
recommendations on contact, then converging clean (findings 4+4 → 0+3 → clean). Five decisions:

1. **Log-accumulate (OQ1):** both-ends full-identity markers `<!-- WF:<key>:<scope>:start/end -->`
   (`scope = task_id`); a task matches only its own `(key,scope)` pair, so tasks **accumulate**
   newest-first instead of clobbering. Fixes the key-half of RISKS #12; a **marker-format change**
   (round 1 killed the "tiny search tweak" framing), **zero migration cost** (no real doc carries WF
   markers — only the throwaway sandbox).
2. **Sectioned replace-or-create (OQ2):** the *same* markers with `scope = section-slug` — replace a
   section in place or create it at a seeded anchor. **Unified with #1 into one sentinel engine**,
   parameterized `(scope: task_id | section-slug) × (placement: prepend | replace-or-create)`.
3. **Shipping (OQ3): no publish half** — a **second exception** alongside Implementation. No valid
   auto-target exists (`claude/CHANGELOG.md` is hook-parsed semver; `docs/CHANGELOG.md` is absent;
   RISKS/PLAYBOOK are shape-rich and human-curated). RISKS/PLAYBOOK/CHANGELOG/commit stay human at
   Shipping — recorded as the second exception in RISKS.
4. **Cold bundle (OQ4): unchanged** — full `prior_settled` inclusion + a RISKS tripwire; no summarizer
   (measure, don't speculate — rule 8).
5. **Anchors:** seeded, **per-location** `<!-- WF:anchor:<slug> -->` sentinels (shared across keys, so
   `need`+`judgment` interleave under one `OVERVIEW` anchor), not fragile heading text (DECISIONS has
   no `##` heading; headings collide and drift). One-time seed + a **bounded** retrofit (wrap
   ARCHITECTURE's hand-written `## Workflow machinery` section once, else create-if-absent duplicates it).

**Amendment to the settled Need's proof #4 (consciously cleared, rule 3):** the three publishing steps
(design/architecture/judgment) prove `prepare → challenge → record → advance → publish`; **Shipping
proves `prepare → challenge → record` only** (it is terminal — no publish, no advance).

**Also folded:** `*.md text eol=lf` in `.gitattributes` (closes RISKS #10 for docs); the log/section
counting guard and the RISKS #12 fence fail-closed guard are implemented together, with tests for both.
**Next: Step 3 (Architecture)** — the engine's internal factoring and *where* a new ARCHITECTURE section
gets seeded. Sandbox/by-hand; **not committed**.

### 2026-07-14 — Workflow machinery M4 (complete the step set): Step 1 (Need) settled
Opened **M4** and ran its Need step as a **dogfood on the real M3 machinery** — the first non-toy run of
`workflow.py` (`start → prepare →` a real challenger over **three rounds** `→ record → publish → advance`),
with the canary/receipt honest floor live throughout. Sandbox only; live `~/.claude` untouched; **not committed**.

**Scope — human-sliced this session** (of the M4 defined in the entry below + WORKFLOW's M4 line): build the
**four remaining review-style rows** (`design`/`architecture`/`judgment`/`shipping`) as data, and generalize
`publish` to the document **shapes** they truly write — **log-accumulate** (a dated-log prepend that accumulates
across tasks) and **sectioned replace-or-create** (region-anchoring). **Deferred, recorded:** Step 4's
built-in-tool attacker team, the research-helper, and forcing the cold read (α-2). Deferral criterion is
**mechanism, not effort** — the Implementation team is a genuinely different attack mechanism (built-in code
tools, no prose canary) with an open feasibility question; the four review steps (incl. Judgment) share the
prose-challenger mechanism, so they are cheap rows.

**Two human calls made at Need (R2):** (1) the scope slice above; (2) **RISKS #12 fence half** — the residual
"sentinel-shaped line inside a ``` code fence" path is made **fail-closed (refuse), never a silent overwrite**;
**full** fence-aware parsing stays a narrowed, still-open RISKS #12 (hazard downgraded corrupts→refuses).

**A real latent bug the challenge surfaced (folded into scope):** M3's `need → OVERVIEW` publish matches its
block by sentinel **key alone**, so a *second* task would clobber the first task's entry — `need → OVERVIEW` is
itself a **log-accumulate** target. M4's log-accumulate mode fixes this while preserving the proven single-task
behaviour (a correction, not a churn).

**Proof-of-success (T2):** every new mode proven surgical at the **byte level** on real docs (LF + CRLF,
cross-task no-clobber, fail-closed on malformed input); a column-0 fenced sentinel pair triggers a fail-closed
refusal; each of the four steps dogfooded end-to-end; the 44 existing checks stay green + new tests, on 3.12.

**Converged clean over three challenger rounds (findings 9 → 2 → 0).** **Open for Design/Architecture:** the
log-accumulate mechanism (task-scoped sentinels?), region-anchoring bounds + create-if-absent, Shipping's scope
+ cross-file partial failure, and whether the growing cold bundle needs a selection policy. **Step 2 (Design) next.**

### 2026-07-14 — Workflow machinery M3 (walking skeleton): Step 4 (Implementation) built + proven
Step 4 of the M3 dogfood — the first step that builds and runs real code — is done: the **production
Need-slice machinery**, built in small blocks (each red-teamed before the next), then proven end-to-end on
a toy Need task. All in the **isolated test project**; live `~/.claude` untouched; **not committed** (owner
approval pending).

**What was built (bundle-destined):** `claude/workflow/workflow.py` — the M2 spine hardened, plus the
two-halved `RECIPE` (only the `need` row filled), α-1 `prepare` (bundles the rulebook as a framing header;
ordered COLD→WARM; canary at the end of COLD), the new `publish` verb (D-1, fail-closed, β-2 sentinels),
and a TOCTOU guard on `record`. Plus `claude/workflow/rulebook.md` (nine rules extracted),
`claude/agents/challenger.md`, `claude/workflow/conductor.md`. **Harness-only** (not shipped):
`tools/wf_drift_guard.py` (report-only byte-compare) and three test suites (`tests/workflow/`, **44 checks**).

**Method — the Step-4 team of attackers.** Each block was attacked by four context-free lenses (bugs /
does-it-run / readability / safety) **plus** a custom **fidelity** attacker (does the code match the settled
Need/Design/Architecture?), then — because the fixes touched load-bearing code — a **second adversarial
round** verified each fix closed and hunted regressions. Round 1 caught real defects, all folded: a
whole-file **LF→CRLF flip** on every Windows `publish`; **sentinel-substring corruption** (a doc merely
*mentioning* the marker syntax could be miscounted then overwritten → now line-anchored, column-0); a
**non-ASCII title** crashing `start`/`status` *after* the state write; a **`record` TOCTOU** (a draft edited
between `prepare` and `record` could mint a fresh receipt for unchallenged bytes); an `artifact_path`
**case-collision** (`docs/architecture.md` == `ARCHITECTURE.md` on Windows → renamed `docs/draft-<step>.md`).
The tests then caught a **second** bug the first fix introduced — `read_text(newline=)` is Python 3.13+ and
the developer runs 3.12 — fixed with raw-bytes I/O. Round 2 came back **clean on all four lenses** (no
blocking/material); residual minors are real-system/M4/M5 tripwires, now RISKS #10–#12.

**Proven (T2 — all four proof items met).** On a toy Need ("add a search command"), a **real challenger**
(Sonnet) attacked cold-then-warm over **three rounds** and genuinely converged (blockers → resolved → two
new materials surfaced *by the revision* → resolved → clean round — the adversarial loop working, not a
rubber stamp). Live: each revision **staled the receipt and blocked `advance`** until re-challenged
(proof #1); the canary was verified each round; `publish` did a first-write then an idempotent **re-settle to
one sentinel pair** (proof #2); `advance` opened only on a fresh receipt. The three `record` failure modes
(proof #3) are the automated forced-failure suite; replication-readiness (proof #4) was empirically confirmed
by the fidelity attacker across all five review-style steps. The honest split held: deterministic parts every
time; model-mediated parts (challenger spawn, warm pass) worked and are visible-on-miss.

**Next: M4** (the other four review-style steps, Step 4's built-in-tool team, region-anchoring, forcing).
Shipping the new bundle files (sync.py `MANIFEST` / directory-copy) stays **M6** — deliberately not done now,
since M3 must not touch live `~/.claude`.

### 2026-07-14 — Workflow machinery M3 (walking skeleton): Step 3 (Architecture) settled
Step 3 (Architecture) of the M3 dogfood is settled after a **three-round challenger cycle** (resumed on
Sonnet, converged clean at Round 3). Architecture decides the *internal structure*; M2 already fixed most
of it (marker, six verbs, honest-floor + canary, advance-gate), so this was the **thin Need-slice map**.
Two decisions were the human's to make.

**A — how the challenger gets its shared rulebook: chose A-1 (script bundles it into `context.md`), NOT
A-2 (challenger reads it by path).** A-1 concatenates the extracted nine-rule rulebook into the challenge
bundle, so the rules sit in the one file the challenger provably reads (canary-adjacent). Traceable to the
settled M2 spine — *the script assembles verified-correct context*, and the rules are part of correct
context — and to M3's make-failure-visible philosophy: under A-1 a rules-missing attack can't happen
silently. **Why A-2 lost:** cleaner P4 separation, but presence becomes model-mediated — "ran without its
rules" is a silent, unsignalled miss. **A-3 rejected** (rules inlined in the agent) — fails MUST DO 2's
"extract into one shared file."

**D — does the auto-docs write get its own verb: chose D-1 (new `publish <step>` verb), NOT folding into a
settled verb.** `publish` reads a model-drafted `overview-entry.md` and places it between β-2 sentinels,
with a fail-closed contract (missing/empty entry → no write; malformed/duplicate sentinel pair → refuse
rather than corrupt a real doc; atomic write). Chosen because it leaves the M2-settled verbs (`advance`,
`record`) **exactly intact** — directly consistent with the α-1 ruling last step (don't churn settled
contracts) — and a single-responsibility verb is what proof #2 (idempotent re-run) needs. **Why D-2/D-3
lost:** folding into `advance` (gate) or `record` (runs every round) modifies a settled verb and muddies
re-settle semantics. *Elevated to a human fork mid-cycle:* the challenger flagged that adding a **seventh**
verb to the spine Need MUST DO 1 enumerates is a real interface change R2 forbids picking silently — so it
went to the judge alongside A rather than being pre-filed as builder-tightening.

**The honestly-bounded replication story (the challenger's central catch, twice).** The skeleton's
per-step `RECIPE` has two halves. The **challenge-context half** (context sources + attack angles) is a
frozen contract the **five review-style steps** (Need/Design/Architecture/Judgment/Shipping) reuse by
adding a row. The **publish half** is a v0 seeded on one single-writer-prose slice. **Both halves name
Step 4 (Implementation) as their exception → M4:** its *team of attackers* (four context-free built-in
tools + one custom fidelity subagent) doesn't use the cold/warm/canary/receipt machinery on the challenge
side, and it writes code, not sentinel-prose, on the publish side. The challenger caught this same
over-generalization first on the publish half, then — after the fold — on the challenge half I'd declared
clean; both are now bounded, and M3 claims only what it proves (the Need slice of each), with M4
validating per-step fit as it builds, not pre-certifying it.

**Operator-habit fit (warm pass).** The Need-slice code reaches the isolated test project by a
**per-iteration** repo→test-project copy — a *third* sync direction `sync.py` doesn't cover. Because the
operator's documented habit is tool-mediated propagation / never manual-diff, that copy gets a cheap
**report-only byte-compare drift guard** modeled on `sync.py status` — harness tooling, not shipped
machinery — so a forgotten re-copy that runs stale code is made visible, not eyeballed.

**Dogfood method note (reusable):** the challenger ran on **Sonnet, resumed across three rounds**, ruling
each of its own prior findings resolved-or-not by cite-the-line. It caught six real fit findings (five
material Round 1, one residual Round 2), all folded; the cargo-cult check (Step 3's job) did exactly its
job — the recommendation didn't flip this time, but the *architecture's honesty* changed materially. M3's
own dogfood record stays **manual** (this entry, by hand).

**Next: Step 4 (Implementation)** — build the Need-slice code in small tested blocks and run it end-to-end
on a toy task. Architecture artifact preserved in the session scratchpad (`m3-architecture-draft.md`,
settled). **No commit yet** (owner approval pending).

### 2026-07-14 — Workflow machinery M3 (walking skeleton): Step 2 (Design) settled
Step 2 (Design) of the M3 dogfood is settled after a **three-round challenger cycle** (resumed on
Sonnet, converged clean at Round 3). Design decides the *approach*; two decisions were in scope.

**α — cold/warm challenge delivery: chose α-1 (ordered-visible, honest), NOT α-2 (presence-
sequenced / forcing).** α-1 hands the challenger one bundle (cold + warm, delimited), instructs
"cold verdict first," and returns verdicts in order — honestly labelled as *surfacing* whether a
cold read happened, **not forcing** one. Traceable to the Need: MUST DO 3 sanctions ordered-visible
and requires honest *separation*, **not** forcing. Chosen because a walking skeleton should stay
thin and **leave the M2-settled verbs intact**, and because forcing lives in the *shared* machinery
(one `workflow.py`, one adaptable challenger), so adding it later is a single-site change.
**Why α-2 lost:** it makes cold-read contamination impossible (under our threat model) but only by
**extending the M2-settled contracts** — `prepare`→two-phase, `record`→per-phase, +a warm-release
gate — too much settled-architecture churn for a thin skeleton now, and cheaply reversible later.

**The conscious call being ratified (challenger's observation):** for *this one decision* we accept
a failure mode with **no clean trace** — a warm-contaminated "cold" verdict is *suspectable, not
detectable* — which the firing machinery elsewhere refuses (the M2 precedent against self-authored
"confident mistakes"). Defensible from the record: the Need author put ordered-visible on the table
knowing its failure isn't cleanly visible.

**Forcing deferred to an *observable* trigger** (not the killed "detect contamination" trigger):
when the warm set grows materially beyond `OPERATOR.md`, or when the M4/M5 control layer is built.
**Owner-anchored** on the `WORKFLOW` M4 build-plan line so the deferral isn't forgotten (P2).

**β — auto-docs authorship: chose β-2 (model drafts prose, script places between sentinels).** The
model writes the settled-Need prose; the script places it between stable sentinels — **prepend
newest-first** on first write (matching `OVERVIEW`'s real prepend-log convention), **replace in
place** on re-settle. Structural idempotence (no duplicate block) satisfies proof #2; semantic drift
between redraws is accepted (proof #2 forbids duplicates, not drift). Keeps the honest split
**model owns wording, script owns placement**. **Why β-1 lost:** a deterministic template is rigid
— real `OVERVIEW` entries are prose, not fielded — and adds a fiddly structured-field contract.
Confirmed **no M4 scope leak**: sentinels do single-writer write-placement, not shared-doc hashing
(region-anchoring stays M4).

**Dogfood method note (reusable):** the recommendation **flipped α-2 → α-1 mid-cycle** because the
challenger disclosed a cost the builder had missed (α-2 extends settled M2 verbs) — the adversarial
process working as designed, not a builder whim. β-2's two write-mechanism gaps (insertion position;
an over-broad "idempotent" claim) were both closed under challenge. Deferred refinements logged: β
diff-on-re-settle and multi-task position-drift → real system.

**Next: Step 3 (Architecture).** Settled at the human's call; Design artifact preserved in the
session scratchpad (`m3-design-draft.md`, v3). **No commit yet** (owner approval pending).

### 2026-07-14 — Workflow machinery M3 (walking skeleton): Step 1 (Need) settled
Opened **M3 — the walking skeleton**: build the *real* machinery for ONE workflow step (Need), thin
but complete, to prove the builder -> challenger -> judge -> auto-docs pattern before replicating it
for the other five steps (M4). Run as the six-step dogfood (builder + a fresh challenger subagent per
round + human judge), same as M1/M2. **Step 1 (Need) is settled** after a **five-round challenger
cycle** (findings converged 11 -> 4 -> 1 -> 0-clean). The settled Need lives in `OVERVIEW` (top status
entry).

**Scope decided (human judge):**
- **Skeleton the Need step first**, proven in an **isolated test project** (`init-project-docs`-
  scaffolded docs; its own project settings; live `~/.claude` never touched).
- **Nudge hook -> M5** (not M3): M3 is the model-driven core + auto-docs; the nudge — already proven
  live in the M2 spike — joins the ambient control layer later. The `PreToolUse` skip-warner is
  Implementation-specific, also out.
- **Auto-docs writes `OVERVIEW` only**; seeding `ARCHITECTURE` (the Step-1 spec's second write) is a
  conscious deferral to M4.

**A settled decision reopened (challenger round 3; human ruled):** `ARCHITECTURE`'s "M3 must design
region-anchoring" is **moved to M4**. In M3 the Need step is the **single writer** of `OVERVIEW`, so
whole-file hashing is correct here. The real trigger for region-anchoring is a doc being **shared
(multiple writers)** — **not** in-place-vs-log, a mischaracterization the challenger caught and killed
twice (`OVERVIEW` is in-place yet becomes shared once Judgment also writes it). Region-anchoring first
bites in M4 at the first shared-writer target — a log (Design->`DECISIONS`) **or** a shared in-place
doc (Judgment->`OVERVIEW`). `ARCHITECTURE` synced this turn (P2).

**Dogfood method note (reusable):** the challenger ran on **Sonnet, resumed across rounds** so each
round drills into the last — judging whether its *own* prior findings were actually resolved
(cite-the-line), not a rubber stamp. It caught a **regression the builder introduced in v3** (the
in-place-vs-log dichotomy) — which is why the *single-writer/shared* and *cold/warm* distinctions are
load-bearing. M3's own dogfood record stays **manual** (this entry, by hand): auto-docs is proven only
inside the throwaway harness, never against the real repo docs.

**Next: Step 2 (Design)** — paused here at the human's call (a clean checkpoint). Need artifact
preserved in the session scratchpad (`m3-need-draft.md`, v4). **No commit yet** (owner approval pending).

### 2026-07-14 — Workflow machinery: M2 condition discharged — live smoke-test passed (caught a real bug)
Ran the live smoke-test that M2's "go, with conditions" verdict was gated on: launched Claude Code
inside the isolated spike project and drove real prompts. **All three live signals confirmed** — the
status line shows `wf: [need!]`; the `UserPromptSubmit` nudge injects the challenge reminder; the
`PreToolUse` skip-warner forces a confirmation on a code write before Implementation.

**The gate earned its keep — it caught a bug the entire off-session suite missed.** The nudge was
*silently inert* live: it printed a bare `{"additionalContext": ...}`, but Claude Code only honours the
wrapped shape `{"hookSpecificOutput": {"hookEventName": "UserPromptSubmit", "additionalContext": ...}}`
and drops the bare form. Worse, the record shows the *earlier* fix (Shipping, same day: bare text →
bare JSON) was itself wrong — bare JSON is the one format that fails. The unit tests passed through
**both** wrong versions because they asserted an *assumed* output shape, not the real contract (now
verified against the Claude Code hooks docs). Fixed in the spike to the wrapped form; the test asserts
that exact nesting.

**Proven without fooling ourselves — registered ≠ executed ≠ honoured.** `/hooks` showed all three
registered; a temporary fire-probe (a log line at the top of each hook) proved Claude Code *executes*
them; behaviour proved the *output* is honoured. The nudge was isolated by moving the project
`CLAUDE.md` aside, so post-fix workflow awareness could come *only* from the injected context. The
skip-warner was isolated with a **self-evidencing two-write test**: with Write auto-allowed, a *doc*
write stayed silent while a *code* write at step `need` forced a prompt — the difference can only be
the hook.

**Honest caveat:** the skip-warner's gate fires, but its custom `permissionDecisionReason` did **not**
visibly surface — a generic "Allow write?" prompt appeared both times. The speed-bump works; the
"here's why" does not show on this setup. Logged as an M3 refinement, not a blocker.

**Verdict: M2's condition is discharged — M2 fully passed, M3 unblocked.** The owed live half is now
proven. The residual (the model *choosing* to spawn the challenger, ~70–80%, unforceable) stands
unchanged and is handled by design — a miss is visible, not impossible (RISKS #9). The spike stays in
the scratchpad (throwaway); the corrected contract (wrapped `hookSpecificOutput` for
`UserPromptSubmit`) is carried into M3 via this entry and the PLAYBOOK recipe.

### 2026-07-14 — Workflow machinery: M2 judged (go, with conditions) and shipped (Steps 5–6)
Ran the last two steps of the M2 dogfood. **Built** the throwaway de-risk spike — an isolated test
project holding `workflow.py` + a per-task marker + two read-only hooks + a status line, all wired by
its *own* project-scoped `.claude/settings.json` so the live `~/.claude` was never touched — then put
it through **Judgment (Step 5)** and **Shipping (Step 6)**.

Evidence (all gathered off-session):
- **Deterministic chain: proven, no false-green.** 28 automated checks cover the marker lifecycle, the
  advance-gate (refuses on *missing* and on *stale*), fail-closed `record` (missing result / wrong
  canary / unreadable artifact each write no receipt), raw-byte hashing (a one-byte edit flips
  fresh→stale), and `advance --force` recording an honest "missing (overridden)". A fidelity attacker
  found no path that writes a green receipt on bad input.
- **Context delivery is load-bearing.** A with/without-context control (two runs per arm) showed the
  operator-specific catch appears only when the machinery hands the challenger `OPERATOR.md`. It did
  *not* flip the gate outcome — realistic proposals carry other generic flaws a cold reader also
  blocks on — which is an honest limit, logged rather than hidden.
- **Payload schemas verified against the docs**, which caught a real bug: the nudge hook printed bare
  text instead of the `additionalContext` JSON Claude Code requires, so it would have been silently
  inert live while unit tests stayed green. Fixed; the test now asserts the injection *format*.

**Verdict: go to M3, with conditions.** The deterministic core clears its bar; the reframed bar
("every model-mediated failure is *visible*") is proven off-session but its live half is still owed, so
M3 is gated on a **live smoke-test** — hooks + status line actually fire in a real session, and marker
transitions read from a fresh chat. Firing is model-mediated (~70–80%, unforceable) by design; the
machinery makes a miss visible, not impossible.

**Theory improvements this dogfood surfaced** (folded into `WORKFLOW.md` challenger rules, and inputs
to building the real challenger at M3): rule 3 — a challenger may attack *any relevant* decision,
including settled ones, defended from the written record, with the **human** ruling on reopen and
reopening **capped** to one round / one hop so it can't cascade endlessly; rule 5 — return the **full
findings list tagged blocking / material / minor**, only blocking+material extend a round; rule 6 —
read in **two passes, cold then warm**, because context sharpens but also anchors. These were
themselves found by turning a fast-model attacker on the proposed changes, which improved all three and
caught the cascade trap. Also fixed an honest-accounting gap the Judgment attacker flagged: the
OVERVIEW proof-of-success said firing rate would be "measured"; that was renegotiated at Design to
"made visible, not measured", and OVERVIEW now matches so no stated bar is silently unmet. The spike
code stays in the scratchpad (throwaway, never bundled under `claude/`); this entry plus the
ARCHITECTURE "Workflow machinery" section are its durable write-up (T1).

### 2026-07-14 — Workflow machinery: structure settled (M2 Step 3, Architecture)
Third step of the M2 dogfood. Settled the internal structure and the boundaries between parts after
one moderate challenger round plus a confirming pass (both light, per rule 7 — the hard calls were
made at Design). Written in full into `ARCHITECTURE.md` ("Workflow machinery" section); the shape and
the decisions that moved:
- **The map:** one `workflow.py` (a command-line tool *and* an importable library) is the spine and
  the by-convention sole author of every truth signal; a per-task `.workflow/marker.json` it owns; one
  *adaptable* challenger agent (`claude/agents/*.md`, a net-new dir); two read-only, non-blocking hooks
  (a self-silencing `UserPromptSubmit` nudge, a `PreToolUse` human-confirm skip-warner); the status
  line extended to show step + receipt state; a few conductor lines in the project `CLAUDE.md`. All of
  it isolated in a throwaway test project's own `.claude/settings.json` — confirmed against the docs
  that `statusLine` and `hooks` are honored at project scope, so the live `~/.claude` is never touched.
- **Six verbs:** `start` (human bootstrap; refuses if a task is already open), `prepare` (assemble the
  context bundle + plant a canary), `record` (check the echo, hash the artifact, write the receipt —
  fail-closed: any failed check writes *no* receipt, exits non-zero, stays visible), `advance` (the
  gate; `advance --force` is a *recorded* human override), `status` (+ the one shared
  fresh/stale/missing function the status line and hooks import), `reset`.
- **Two Design-era cruxes closed here.** Crux (c), the receipt-authorship boundary: **accept-and-
  document, do not enforce** — "sole author" is a convention (the model *can* write those files); we
  accept it because the guarded failure is *omission* (forget to fire → no receipt → visible), and
  faking a receipt on a single-user tool serves no one. And the challenger caught a real clash between
  two settled things — Design's "advance is gated" vs the Need's "warn, never block": resolved with
  `advance --force` recording a visible override, so the gate stops *accidental* skips while the human
  keeps the wheel.
- **Honest ceiling made permanent (crux (b), resolved by reasoning — no experiment needed):** because
  the *model* spawns the challenger, it can read the canary and echo it itself, so the challenge-ran
  light is self-reported *forever*, never "verified." The canary is kept but demoted — it catches an
  *honest* wrong-context mistake (wrong/truncated bundle → echo fails → no receipt → reads "missing").
  This shrinks Step 4: it no longer chases "reach verified," only "does the canary catch a
  wrong-context run."
- **One adaptable challenger** (not one file per step) for the spike — the rules are constant, the
  per-step specifics come from the bundle. Does not prejudge the eventual real system.
- **Honestly deferred (recorded, not solved):** region-hashing inside shared append-logs (the spike's
  hash-gate is valid only for *single-file* artifacts; M3 designs anchoring); backward/regression
  movement (the spike won't exercise it); the `sync.py` directory-copy change for M6 (to be logged in
  RISKS at Shipping).
The confirming pass caught three faithfulness bugs in the *write-up* (a false "logged in RISKS"
pointer; the accept-and-document boundary not actually written down; a "stale" that should read
"missing") — all fixed before settling. Next: Step 4 (Implementation) — build the throwaway spike one
tested block at a time in an isolated test project, then run the experiment (deterministic chain works
every time; the canary reliably catches a wrong-context run).

### 2026-07-14 — Workflow machinery: firing strategy settled (M2 Step 2, Design)
Second step of the M2 dogfood (building the six-step workflow's own machinery; the settled Need is in
`OVERVIEW`). Settled the **firing strategy** after two challenger rounds + a confirming pass. Core
decision: a **deterministic `workflow` script — not the model — is the single independent author of
every verifying signal**, so the model still does the probabilistic acts (spawn the challenger, draft
artifacts) but never vouches for itself. This replaced a first draft where the model authored both an
action *and* its own status — which can only surface crude failures (missing/corrupt), never a
confident mistake (wrong-step advance, wrong-context challenge); the challenger showed that defeats the
Need's "every failure visible" guarantee.

The design:
- **State:** one gitignored, ephemeral per-task marker file — task id, current step, draft/settled, and
  a per-step receipt {challenge-ran, context-hash, artifact-hash}. Committed docs stay the cross-task
  memory; the marker is only the live task's state (absent = machinery inert here).
- **Two genuinely-deterministic guarantees** (confirmed solid by the confirming pass): the
  "challenge-ran" light is keyed to the artifact's **content-hash** and the status line hashes the
  *live* artifact directly, so any revision flips it to `stale` (no stale-green); and **advance is
  gated** — the script refuses the next step without a fresh receipt matching the current artifact, and
  even a direct-write bypass shows `MISSING` on the new step. Wrong/premature advance and stale-green
  are both caught.
- **Context correctness — honest floor + an upgrade to test.** Hashing the context *bundle* only proves
  the file is intact (which the script already knew) and the hash is couriered back by the model — so
  it is *not* proof the challenger consumed the right context. Decision (with the user): design the
  **honest floor** — label the context light *self-reported* (`chal:ok(self)`), never a false
  "verified" (the Need forbids a false "verified" but allows an honest "not sure"). The **upgrade** to
  attempt in the experiment: embed a fresh secret **canary token inside the bundle** that the
  challenger can only echo back if it truly read the content (real proof of *consumption*), earning
  "verified" only if that echo can also reach the script through a channel the model can't fake.
- **Nudge:** a `UserPromptSubmit` hook injects "a challenge is owed" **only when one actually is**
  (draft step, no fresh receipt) — self-silencing, not every-turn (every-turn cries wolf and gets tuned
  out).
- **Skip-warner:** a `PreToolUse` hook using `permissionDecision:"ask"` — a **human confirm**, never a
  block or a model-only whisper (matches "warn, human consciously clears"). Must distinguish *code*
  writes from *doc/artifact* writes so it doesn't fire when the builder writes its own design doc.
- **Entry:** natural-language bootstrap; the status line lighting up is the confirmation it took.
- **Dropped** the `SubagentStop` hook — open Claude Code bug #7881 means it can't reliably say which
  subagent finished or see its input, so it added nothing once we stopped trusting it.

What Step 4's experiment must de-risk (the cruxes the rounds surfaced): **(a)** the marker lifecycle
start→advance→reset from a *fresh chat*, each transition force-failed to confirm it honestly reads "not
done" — including that a *wrong* advance is detectable; **(b)** context *consumption* via the
canary-echo (a wrong/truncated-context run must read `stale`/`MISSING`, never `ok`), and whether that
echo can reach the script un-forgeably — else keep the honest self-reported label; **(c)** the
receipt/marker **authorship boundary** — "script is sole author" is a *convention* (the model *can*
write those files directly), sound under the omission threat model (forget to fire → visible) but not
enforced; decide at Architecture whether to enforce/tamper-detect or accept-and-document. Effort note:
ran Design lighter than Need (2 rounds + a confirming pass vs Need's 3), per challenger rule 7. Next:
Step 3 (Architecture) — marker/receipt file layout, the `workflow` script's verbs, and the
authorship-boundary decision.

### 2026-07-13 — `sync.py status` built & verified (Steps 2–5 of the pilot)
Implemented the report-only `status` command: a git check (uncommitted / ahead / behind / diverged,
via a timeout-capped `git fetch` that degrades to "couldn't reach GitHub" when offline) plus a
byte-compare of the `MANIFEST` bundle files against the live `~/.claude` (the repo-vs-live gap no git
command can see). It reports every condition that applies at once, returns exit 0 only when fully in
sync (else 1), and changes nothing. Reused the existing `MANIFEST` as the compare set and mirrored
`update()`'s subprocess style; `GIT_TERMINAL_PROMPT=0` + a fetch timeout keep it from hanging on a
dead network. Verified end-to-end on throwaway repos + a fake `HOME`: 17/17 checks across
not-installed, in-sync, repo-ahead-of-live, unpushed, GitHub-ahead, uncommitted, offline, and
plain-copy — plus a writes-nothing assertion on both `~/.claude` and the working tree. Testing caught
one real bug: an em dash in the output mangled on the Windows console, fixed to plain ASCII (matching
the rest of `sync.py`). Pending Step 6 (Shipping): version bump, `CHANGELOG`, and the commit/push
(user approves).

### 2026-07-13 — Workflow M1 (validate by hand) passed; two lessons folded into the theory
Ran the first real task (`sync.py status`) through the six-step adversarial workflow by hand (M1 in
`WORKFLOW.md`) and judged it a pass: it made a visibly better decision than a normal chat — the
challenger forced a throwaway experiment that killed an unsafe timestamp-based "repo is newer → run
install" hint before it became code, and the questioning reshaped the feature from an overwrite-guard
into a read-only status readout — and it left docs a fresh chat could resume from. Two lessons folded
back into `WORKFLOW.md`:
1. **The AI challenger is only as sharp as the written context it's handed.** The catch that reshaped
   the task ("I never edit the live files, so `install` can't overwrite them") was a tacit working
   habit written down nowhere, and a challenger subagent inherits none of the main chat's memory — so
   the human, not the AI, had to catch it. Fix: added **`docs/OPERATOR.md`** (repo-specific "how I
   work" facts, handed to the challenger each task) and extended challenger rule 6.
2. **"Match effort to novelty" (rule 7) doesn't fire by itself.** M1 ran near-full challenge rounds on
   a small, familiar feature and felt heavy. Fix: rule 7 now opens a task/step by sizing the work and
   setting the round count up front, starting light for familiar changes.
Next milestone: M2 — technical design + de-risk reliable automatic firing.

### 2026-07-13 — `sync.py status`: Need settled (Step 1 of the by-hand workflow pilot)
First real task run through the six-step adversarial workflow (`docs/WORKFLOW.md`, M1) by hand —
Claude as builder, a subagent as challenger, the user as judge. Step 1 (Need) reshaped the task twice:
1. **Direction can't be guessed from timestamps.** The first idea had `status` say which side was
   "newer" and recommend capture-vs-install. A throwaway experiment killed it: git stamps working-tree
   files at *pull/clone* time (not edit time) and `install` (`copy2`) preserves mtime, so after an
   unrelated pull the repo can look "newer" than an un-captured live edit — a timestamp-based "run
   install" hint would then destroy that edit. So the tool never infers direction from mtime.
2. **The original risk-#3 danger doesn't apply.** Established that the sole developer always edits in
   the repo then installs, never editing live files — so "install overwrites forgotten live edits"
   never occurs. The task was reframed from a danger-guard into a **report-only status readout**.
**Settled Need:** `sync.py status` reports, in plain English, where you stand across the whole chain —
**GitHub ↔ repo ↔ live `~/.claude`** — and what to do next. It never acts (no commit / push / pull /
install / file edits), reports every condition that applies at once, and degrades gracefully offline,
with no remote, or on a plain non-git copy. Its uniquely valuable part (no git command can see it):
"your live `~/.claude` is behind the repo — you haven't installed the latest." *How* to detect the
repo-vs-live gap and whether to emit a scripting exit code are Step 2 (Design). See OVERVIEW; RISKS #3
reframed.

### 2026-07-13 — Adversarial phased workflow designed & documented (`docs/WORKFLOW.md`)
Worked out a major new direction and captured it in `docs/WORKFLOW.md`: turn the declarative rules
into an **active six-step workflow** — Need → Design → Architecture → Implementation → Judgment →
Shipping — where at each step a *builder* proposes, a separate *challenger* (a subagent) attacks
across multiple rounds, the human judges, and the docs write themselves. Genuinely new vs. today: the
**challenger** (nine behaviour rules) and making the rules *run*; the rest maps onto existing
R/P/D/T + OODA. **Not built** — this records the design only; next is M1, validate the flow by hand
before building any machinery (R4 gate). Design settled across a long plan-mode session and persisted
so a fresh conversation can resume from the docs (the workflow's own lifecycle rule).

### 2026-07-13 — Status line: show context tokens and the quota reset time
Refined the status line's two data fields per the user (still v0.3.3, unreleased, so folded into
that release rather than a new version). `ctx` now shows the raw token count against the window
size beside the percentage — `ctx:8% 15.5k/200k` — from `context_window.total_input_tokens` (the
exact number behind `used_percentage`: input + cache, current usage, not output) over
`context_window_size`. `5h` now appends the window's reset time — `5h:34% @15:42` — from
`rate_limits.five_hour.resets_at` (a Unix epoch in seconds; `datetime.fromtimestamp` renders it in
the machine's local clock). Chose the **absolute** reset time over a relative countdown (`2h13m`)
so it never goes stale between refreshes and needs no `refreshInterval` polling — the line only
re-runs per message, so a countdown would sit frozen until you typed. Token counts abbreviate to
k/M to fit. Verified against payloads (200k + 1M windows, missing tokens/reset, floats, empty):
correct render — the reset clock matched an independently-computed local time — exit 0, no crash.

### 2026-07-13 — Version-control the docs; add `enable-statusline` to wire it per machine
Two follow-ups to the status-line entry below, both agreed with the user. (1) **Removed `docs/`
from `.gitignore`** — it had been ignoring the whole project doc set (this decision log,
`OVERVIEW`, `ARCHITECTURE`, `RISKS`, `CONTRIBUTING`, `PLAYBOOK`), so the methodology's own P1/P2
records were local-only: missing from a fresh clone and never synced. Only the root `CLAUDE.md`
was meant to be local (repo-navigation context); `docs/` being ignored looked unintentional — now
tracked. (2) **Added `sync.py enable-statusline` / `disable-statusline`**, mirroring
`enable-hook`/`disable-hook`: they write or remove the `statusLine` block in the personal
`~/.claude/settings.json` using this machine's `sys.executable`, so a new box wires its own
interpreter with one command instead of a hand edit — RISKS #7 resolved. Factored the shared
interpreter-path logic into `_python_command(script_rel)` so the hook and the status line build
their command identically (one home for the RISK #6 "never a bare python" rule). Verified
enable/disable against a throwaway home: enable adds the block (with `sys.executable` + the
deployed `statusline.py` path) and preserves other keys, re-enable refreshes idempotently,
disable removes only our key, and a second disable is a no-op.

### 2026-07-13 — Added a custom Claude Code status line to the bundle
Added `claude/statusline.py` — a stdlib-only (`json`) renderer that Claude Code runs on each
status refresh, printing a compact monochrome-green `mdl:… eff:… ctx:… 5h:…` line: model,
reasoning effort, context-window %, and 5-hour Max quota %. Those fields come straight from the
JSON Claude Code pipes in on stdin, so there is **no transcript parsing** — the docs confirm
`context_window.used_percentage`, `effort.level`, and `rate_limits.five_hour` are provided
directly. Chosen as Python (not bash + `jq`) to honour the repo's standard-library-only rule and
avoid depending on Git Bash/`jq` being installed; it reuses the same interpreter path as the
update hook. Optional fields degrade to *omitted* segments (`effort` and `rate_limits` are absent
for effort-less models / API-key accounts), and context shows `--` before the first API call — so
the line never shows an empty key or a misleading 0%. Added `statusline.py` to `sync.py`'s
`MANIFEST` so `install`/`capture` carry it like any bundled file, and wired it live via a
`statusLine` block in `~/.claude/settings.json`. **Known gap (RISKS #7):** `settings.json` is
personal and not bundled, so a fresh machine gets the script but not the wiring until an
`enable-statusline` command (mirroring `enable-hook`) is added — deferred as a follow-up. Bumped
VERSION 0.3.2 → 0.3.3. Verified against six stdin payloads (full, no-effort, no-quota, empty,
float-rounding, garbage): correct line, exit 0, no crash; bundle and live copies byte-identical.

### 2026-07-05 — Cross-platform via a single Python script; `.ps1` retired
Replaced the two Windows-only PowerShell scripts (`install.ps1`, `capture.ps1`) with one
cross-platform `sync.py` (`install` / `capture` subcommands, standard-library only). Chosen
because the user runs Python on every machine and wanted zero installs — bash isn't native
on Windows, PowerShell 7 isn't native on Linux, but Python 3 is present everywhere.
`Path.home()` resolves `%USERPROFILE%` vs `$HOME`. The file manifest now lives once inside
`sync.py`, so **RISKS #1 (duplicated manifest) is closed** and OVERVIEW roadmap stage 3
(cross-platform) is done. Added `.gitattributes` (`*.py eol=lf`) so the Linux shebang
survives Windows edits. Verified on Windows against a throwaway home: install lands all 3
files (hashes match), re-install backs up + refreshes, capture round-trips, bad usage exits
non-zero. Now confirmed on real Linux (Ubuntu) too: `HOME=/tmp/… python3 sync.py install` resolved
`$HOME`, created the nested `skills/…` path, and deployed all 3 files.

### 2026-07-05 — Root CLAUDE.md is local-only (gitignored)
Created a project-level `CLAUDE.md` at the repo root so working *in this repo* loads
repo-specific context on top of the global `~/.claude/CLAUDE.md`. It is added to
`.gitignore` and **not committed**, to avoid confusion with the bundled `claude/CLAUDE.md`
(which is the global core that ships to `~/.claude`). Trade-off: the root file won't sync
across machines — acceptable, since its content is repo-navigation only.

### 2026-07-05 — Project docs scaffolded
Standard documentation set created via the `init-project-docs` skill, following the personal
working methodology's naming convention. Roadmap framed around git-based sync and future
cross-platform support (see `OVERVIEW.md`).
