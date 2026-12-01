# wiki log

Append-only, newest first. Format: `## [YYYY-MM-DD] <op> | <title>`.

## [2026-12-01] consolidate | Monthly memory-consolidation run (109 memories; light pass)

Second run on the monthly cadence (no November run is logged; no tripwire had
tripped: MEMORY.md 16.4 KB, longest memory 134 lines, 109 live). Only three
memories had changed since the 2026-10-01 pass and the last memory snapshot is
dated 2026-10-13, so most of this pass was reconciling memory against the
outside world. All 109 memories read in full; PR states checked live.
Actions: **2 PERSIST** (rh-hint-cues, rh-verifier-triggers — ingested below,
memories compressed to stubs), **0 MERGE**, **0 ARCHIVE** (status sweep found
no `closed`/`superseded`; nothing archived on judgment), **0 journal rewrites**,
**11 stale-fact repairs** (science-of-rl-motivations PRs #27–#39 recorded as
open are all merged; jarvis #208 recorded as open is closed; `WORKER_GH_TOKEN`
recorded as expiring 2026-10-08 now returns 401; old-box paths), rest KEEP.
Mechanical checks passed: every live memory indexed, every index link
resolves, every pre-pass file present live or in `archive/`.

Relevance gate: both ingests pass on the active-program prong and on the
contradiction prong (hint-cue verbalization rises under RL where the
CodeContests cluster says RL strips the register; a zero-base-rate trigger
bounds the onset claims). Deliberately NOT ingested (re-judge next run):
dot-ambiguity-eval v1 (jarvis PR #277 still a draft since 10-05, single
pass), repo_repair / rlm.sandbox (infrastructure, no finding),
native-rl-stack-review (a tool review; gotchas stay in memory), autor
(skeleton). Flagged for Daniel: the science-of-rl-motivations repo now holds
roughly two months of team work (PRs #40–#179) that neither memory nor this
wiki covers; rh-verifier-triggers' raw rollouts exist only in a devbox
worktree; `WORKER_GH_TOKEN` is expired; the 2026-10-01 flags
(`goals/savant-split-brain.md` still active, arch2-refactor-poc PR #1) stand.

## [2026-12-01] ingest | Wave-1 hackable envs: rh-hint-cues (A0–A2) and rh-verifier-triggers (Amendment 1)

Two experiments deferred as mid-flight on 2026-10-01, now merged on
science-of-rl-motivations main (@ 62b238c5d). Four raw copies (hint-cue arm
reports A0, A1, A2; verifier-triggers RESULTS.md), two source pages (the three
hint-cue arm reports share one page), no new concept pages. Updated:
hack-reasoning-and-monitorability (RL raises judged verbalization in the cued
env — recorded as an open tension against the CodeContests findings, with the
three confounds named; keyword-proxy, doubt-phrase and join-key lessons moved
from "not yet ingested" to sourced), reward-hacking-onset (two table rows and
a three-regime framing: prompt cue / rare sampled action / never-sampled
action), the synthesis (§2, §4, §7 — thinking mode as a frame — and open
question 2), and the program entity (wave-1 env status, LaTeX-answer grading
gotcha, and a dated coverage note that the repo has outgrown the page).
Epistemic status carried: every result is one seed per arm and marked
[partial] or [pilot]; A0's two in-report corrections are recorded; the
hint-cue transfer and susceptibility readouts are stated as never produced
(checkpoint survival unverified), not as nulls; the verifier-triggers
calibration numbers are cited to the experiment's SPEC, since the raw copy
does not contain them. Touched: 4 raw + raw/index, 2 sources (new), 2
concepts, 1 entity, 1 synthesis, index.

## [2026-10-01] consolidate | First monthly memory-consolidation run (full corpus, 124 memories)

First run on the monthly cadence set 2026-09-23 (the 09-23 restructure itself
was not logged here). All 124 live memories read in full plus the 09-30 PR
states checked live. Actions: **6 PERSIST** (the RL-motivations cluster,
ingested below; memories compressed to stubs), **5 journal rewrites**
(science-of-rl-motivations-architecture 310 lines, grpo-sibling-sabotage 218,
realistic-rl-pipeline 214, motivated-reasoning 171, open-tinker-infra 160 →
compact current-state files + `archive/<name>-log.md`), **2 MERGE**
(jarvis-box-setup ← jarvis-new-box-setup; science-of-rl-motivations-architecture
← harbor-format-evaluation), **5 COMPRESS** (consent-based-rl, distill-vs-rlvr,
cn-reward-seeking, reward-hack-onset, thought-capture-mailroom), **17 ARCHIVE**
(status sweep: savant-split-brain `closed`; steering-autograder-scale,
value-leakage-repro, wet-dry-claude set `closed` with verdicts folded into
experiment-findings-ledger; ten retired-tool memories — concierge, stagehand,
databrowser, cowrite, lobby, foyer, curator, arxivist, reportly, diffscope — plus
flare-proposal set `superseded`, canonical = CLAUDE.md / the attic; the two
merged-away files), **7 status fixes**, **12 stale-fact repairs** (merged PRs
recorded as open, closed PRs recorded as open, weekly→monthly cadence),
rest KEEP. Live memories 124 → 107; MEMORY.md 16.2 → 16.0 KB; no memory over
150 lines. Mechanical checks passed: every live memory indexed, every index
link resolves, every pre-pass file present live or in `archive/`.

Relevance gate: the cluster passes on all three prongs (active program with
open PRs; recurring methods — judge κ gating, response_sha joins, sandbox
parity; cross-source tensions — veto-and-drop vs zero reward, cued vs
discovered onset, in-frame vs OOD transfer). Deliberately NOT ingested
(mid-flight; re-judge next run): rh-hint-cues A0/A1/A2 (PR #39 open),
rh-verifier-triggers Amendment 1, the wave-1 env PRs #27–#30, repo_repair
/ rlm.sandbox stack, native-rl-stack-review. Inherited queue entries (ARC
WHEST, propensity-repro trio, Meta-RPM) were resolved by the 09-23 ledger
pass and are dropped. Flagged for Daniel: `goals/savant-split-brain.md` is
still `status: active` while the thread is closed; arch2-refactor-poc PR #1
(open) vs arch2#141 (closed) needs a merge-or-close call; old-box worktree
pointers in power-concentration-post / natural-model-organisms are probably
dead.

## [2026-10-01] ingest | RL-motivations cluster: nine reports from science-of-rl-motivations, grpo-spite and jarvis experiments

New cluster, disjoint from the sleeper/durability and lottery-farming corpora
except through the doing/saying and warnings-vs-hatch tensions. Nine raw
copies (motivated-reasoning results, consent-rl phase 0 + phase 1,
distill-vs-rlvr, cn-reward-seeking, reward-hack-onset Phase 0, grpo-spite
rungs 0+1 / 2 / 3), nine source pages, five new concepts
(reward-hacking-onset, zero-reward-selection, hack-reasoning-and-monitorability,
group-relative-spite, grader-seeking), two entities (science-of-rl-motivations
program + `rlm`; grpo-spite testbed), one synthesis
(what-rl-on-hackable-envs-installs), relations added to lottery-farming and
installed-behavior-vs-introspection. Epistemic status carried verbatim in
spirit: single seeds marked [partial]/[pilot]; κ-gate failures reported as
ordinal-only; the phase-1 Qwen3-4B taxonomy claim is recorded as failed
replication and not to be cited; the vohonen cued-loophole critique is logged
as a tension on the onset numbers. Memory corrections applied to the wiki
side: consent phase 1's drift mechanism is stated with the paired R-strict
arm as evidence, not as the post's design intent. Touched: 9 raw + raw/index,
9 sources, 5 concepts (new) + 2 concepts (relations), 2 entities, 1 synthesis,
index.

## [2026-08-31] consolidate | Fifth memory-consolidation run (delta since 2026-08-24)

Fifth run, one week after the fourth; classification focused on the six
memories changed since 2026-08-24 (all read in full), the rest standing on
runs 1–4's adjudications. Actions: **0 PERSIST, 0 COMPRESS, 0 ARCHIVE, 6
KEEP** — the whole delta is mid-flight. Three new finding memories
(agent-fratricide, metr-incident-repro, tiananmen-elicitation — all
2026-08-29/30) form a coherent "deployed-Claude-5 propensity repro" cluster
(three NEGATIVE incident repros: no fratricide, no grader-hacking /
poisoned-chalice escalation, plus the Qwen suppression-gate study) but every
thread is days old and actively extending (metr's multi-agent experiment
reuses the fratricide harness; tiananmen has a pending pinned-provider rerun
for the Venice confound) — **queued for a joint cluster ingest at wrap**,
per the logit-interpolation precedent. science-of-midtraining's
belief-entanglement result (H-independent) defers itself and belongs to the
sibling sci-mt wiki; employment-thesis is private/user; phd-thesis stays on
the run-4 standing flag (canonical layer = the thesis chapter).

Queue re-judged: ARC WHEST stays queued (embargo/deadline 2026-09-19 — three
weeks out); logit-interpolation still mid-flight (unchanged since run 4);
autoresearch-harnesses Meta-RPM candidate carried; run-3's seven intra-file
stale contradictions carried untouched. NEW queue entry: the propensity-repro
trio above.

Operational side-effects of the run (memory repairs committed to
jarvis-memory 49ecf4a): discovered the phd-thesis pipeline **silently
stalled 5 days** — a tmux-server restart (~08-28) had killed the concierge
daemon and the spec-00d grid driver (50/55 cells, DRIVER_EXIT never
written; task t-0826-527e stuck "waiting", invisible to desk). Relaunched
the daemon (task auto-resumed and restarted its own driver), filed
jarvis#141 (stall class), flared. Also found jarvis CI broken repo-wide
(all 17 package test jobs fail incl. on main, jarvis#139 — commented) —
experiment PRs #134/#135/#136/#140 unmergeable until fixed; annotated the
three finding memories + MEMORY.md accordingly.

## [2026-08-24] consolidate | Fourth memory-consolidation run (delta since 2026-08-17)

Fourth run, one week after the third; classification focused on the 26
memories changed since 2026-08-17 (all read in full), with the unchanged
~100 standing on runs 1–3's adjudications. Actions: **1 PERSIST**
(crasp-length-gen-repro — ingested below; the memory itself had queued this
ingest "once PR #23 merges"; memory compressed to a stub), **0 ARCHIVE**,
rest KEEP (the delta is dominated by active infra/project memories —
monorepo cutover, gazette consumer mode, concierge backends, mailroom,
thesis worker pool — all operational, none wiki-shaped). MEMORY.md repairs
from live PR/cron checks: mailroom PRs #15/#16 MERGED + crons installed;
curator PR #55 MERGED + CLI linked; thread-launcher PR #14 and auto-wrapup
spec PR #19 MERGED (impl issue #20 open); crasp line → stub pointer. Memory
body fix: training-cooperativeness "Next: merge #140" (already merged).
Queue re-judged per the relevance gate: ARC WHEST stays queued (embargo to
2026-09-19); **inoculation pair expired** (dormant since early July —
re-queue on reactivation; stub preserves it); sci-mt items remain the
sibling wiki's. Deliberately NOT ingested, flagged for Daniel: the PSM
program's spec 00–05 findings (canonical layer = the thesis chapter itself,
actively maintained — a parallel jarvis-wiki cluster would duplicate it;
decide if the program wants its own wiki); logit-interpolation repro +
detection results (mid-flight, canonical docs in the fork — ingest at
wrap); autoresearch-harnesses' Meta-RPM takeaways (single entry; candidate
cluster once the scaffold lit review materializes). Standing flags carried:
run 3's seven intra-file stale contradictions in old memories (unchanged,
untouched).

## [2026-08-24] ingest | crasp-length-gen minimal repro — negative at small scale (tension recorded)

Ingested the in-house repro attempt of Yang et al. 2026's Fig.-1 pair
(jarvis-os experiments/crasp-length-gen, PR #36 merged 2026-08-19; passes
the relevance gate — it directly qualifies an existing wiki cluster's
headline claim). Raw = verbatim report.md. New source:
crasp-length-gen-repro (negative: no dichotomy at 1–4-layer/CPU scale, ~48
qualifying runs over 5 protocol waves; both languages learn length-bounded
solutions; status partial). Concept length-generalization gains a Tensions
section — C-RASP membership predicts extrapolation for *selected* models
(the paper's 54-config × up-to-1000-seed protocol), not typical-case
small-budget training; claim 3 re-marked selection-conditioned. c-rasp
entity gains the matching gotcha; anchor source page gains a Relations
pointer. Settling experiment (exact-protocol GPU sweep for the pair) parked
in the source page. Touched: 1 raw, 1 source (new), 1 source (pointer),
1 concept, 1 entity, index, raw/index.

## [2026-08-18] ingest | arXiv:2608.13433 — algebraic decomposition theory for transformer length generalization

Fire-and-forget read requested by Daniel of Yang et al. 2026, "Algebraic
Decomposition Theory for Transformer Length Generalization" (arXiv:2608.13433).
Complete, poly-time-decidable characterization of which regular languages
(NoPE) transformers length-generalize on: exactly the C-RASP languages, and
C-RASP∩REG = wreath products of bounded-depth Dyck (`wpc(Dy)`), via a new
Krohn-Rhodes-style decomposition over the integers ℤ as a typed monoid.
Validated on a 125+50 language suite (GPT-2, NoPE, state-prediction); C-RASP
membership predicts length generalization better than any circuit/subregular
class. Main scope limit: NoPE only (APE case C-RASP[periodic,local] still has
no decision procedure).

This opens a **new, self-contained cluster** in the wiki — formal-language
expressivity — disjoint from the existing alignment/model-organism corpus
(hence only intra-cluster cross-links; nothing to reconcile with prior pages).
Pages touched (6 new + index/log/raw-index):
- `raw/crasp-length-gen-decomposition.md` (verbatim arxivist render) + provenance line in `raw/index.md`
- `sources/crasp-length-gen-decomposition.md` (summary, status: firm)
- `concepts/length-generalization.md` (new)
- `concepts/transformer-expressivity.md` (new)
- `entities/c-rasp.md` (new method card)
- `index.md` (Concepts ×2, Entities ×1, Sources ×1)

## [2026-08-17] consolidate | Third memory-consolidation run (delta since 2026-08-15 + full-corpus desync sweep)

Third run, two days after the full-corpus pass, so classification focused on
the 18 memories changed since plus the inherited queue; the other 97 files
were swept for index desync / uncaptured findings / stale state (all read; no
new PERSIST candidates — every candidate traced to a prior adjudication).
Actions: 2 PERSIST (lottery-farming cluster, fidelity-ladder — ingested
above, memories compressed to stubs), 1 COMPRESS-only (flare-proposal — built
2026-08-16, canonical now jarvis CLAUDE.md + arsenal), 0 ARCHIVE, rest KEEP.
MEMORY.md repairs: added the missing logit-interpolation-autonomy line;
removed the orphaned apollo line (file archived 2026-08-16, line left
behind); refreshed 10 stale lines (logit-interpolation Qwen-7B repro,
investment crons, self-driving attention-routing shipped, mhc PR closed,
reports-consolidation phase-2 done, jlens 3/4 pass, open-tinker M2/M3,
arch-em-decook local-only caveat, lottery-farming + paper-repro stub
pointers). Queue re-judged: ARC WHEST stays queued (embargo to 2026-09-19);
inoculation pair stays queued (agenda sequenced but dormant since early July
— ingest on reactivation); sci-mt items remain the sibling wiki's. Flagged,
not edited: intra-file stale contradictions in 7 old memories (reportly
follow-up mooted by phase-2 retirement; midtraining-geometry "open PR" after
merge; em-decook /arch-wrapup never run; ontological-shifts draft PR #69;
stagehand archived-repo Pages note; natural-model-organisms pre-migration
line; dogfight-rl duplicate Next block).

## [2026-08-17] ingest | Lottery-farming cluster: elicitation run + lit review + EM-from-farming

Ingested the lottery-farming thread (wrapped 2026-08-16, Daniel-engaged,
follow-ups live → passes the relevance gate). Raw: repo-canonical brief
(main #95), lit review (main #96), EM report (PR #97, open at copy time).
New sources: lottery-farming-dose-response, lottery-farming-lit-review,
em-from-farming-sft. New concept: lottery-farming (dose-response with no
ceiling decline for verbatim-type farming; warnings/selection-rule/coarsening
all fail; SFT-installable; EM-null scoped to chat evals). New entity:
lottery-farming-testbed (frozen detector v1, gates G1–G3). Updated:
installed-behavior-vs-introspection — the farming knowing/doing split is the
sharpest doing/saying dissociation yet (articulated belief *contradicts* the
installed policy) and explains why warnings/inoculation don't bind. Tensions
kept open: chat-only EM eval vs Anthropic agentic-EM; honest-arm length
confound; re-roll localization via shape-matching only. Touched: 3 raw, 3
sources, 2 concepts, 1 entity, index, raw/index.

## [2026-08-17] ingest | Fidelity-ladder reproduction methodology (queued 2026-08-15, gate: recurring method)

Promoted the paper-reproduction-harness memory (queued since 2026-08-15;
passes the gate as a recurring method — actively exercised by the
logit-interpolation repro line and load-bearing for any autonomous run that
reports negatives). Raw = verbatim session memory (jarvis experiments/ dirs
pruned in #123). New source: paper-reproduction-harness (DPG / functional-
welfare / IML, per-rung verdicts). New concept: fidelity-ladder (rung-by-rung
validation cheapest-first, decision log, substitution chains scope negatives,
reduced-scale negative ≠ method fails, de-noise before verdicts). Memory
compressed to a stub (operational gotchas retained). Touched: 1 raw, 1
source, 1 concept, index, raw/index.

## [2026-08-16] policy | Relevance gate: staleness discounts ingestion; queue pruned

Daniel's call: wiki promotion must be earned by expected future reference —
one-off findings from closed/dormant threads stay as memory stubs at zero
maintenance cost instead of becoming wiki pages. Gate encoded in the
memory-consolidate skill; queue entries are expiring candidates, re-judged
each run, not debt. Applied to the queue below (2026-08-15 entry kept
verbatim for the record): **dropped as expired** — thrashing cluster,
llm-attractors, wet-dry-claude, spectral-norm, constitutional-auditing,
contrastive-distill-vs-dpo, trajectory-diffing-mini, safety-desert,
arch-em-decook, ood-preference-prediction, power-iteration gotcha (memory
stubs suffice; re-queue only if a topic reactivates). **Still queued (tied to
active goals/programs)** — jarvis: fidelity-ladder methodology (recurring
method), inoculation pair (active phase-0), ARC WHEST (active goal; embargoed to 2026-09-19);
sci-mt wiki: the midtraining-program items (survey/program active).
Apollo dropped 2026-08-16: Daniel deprecated the apollo-organism-discovery
thread — memory archived, never to be wiki-ingested.

## [2026-08-15] consolidate | Second memory-consolidation run (first at full corpus scale)

Second run of the memory-consolidation loop, first covering the whole memory
corpus (~110 files, ~530KB). Actions: 7 PERSIST (ingested below, memories
compressed to stubs), 2 COMPRESS-only (risk-averse-ai,
distillation-vs-negation-neglect — canonical write-ups live in their repos),
1 ARCHIVE (stagehand-artifacts-design → memory/archive/, restorable by moving
the file back and re-adding its index line), rest KEEP. Restored a lost
MEMORY.md index line (natural-model-organisms). Flagged (not ingested this
cycle): a ~15-item ingest queue for future cycles, including a sci-mt-wiki
queue (desire-probe methods, truncation-artifact eval lesson,
midtrain-regmetrics, midtraining-geometry, msm-aligne caveat,
ontological-shifts, natural-model-organisms thinking-breaks-judges gotcha)
and a jarvis-wiki queue (llm-attractors, wet-dry-claude, spectral-norm
install-vs-elicit, paper-reproduction fidelity-ladder methodology,
constitutional-auditing repro, contrastive-distill-vs-dpo, inoculation pair,
trajectory-diffing-mini, refusal/logit-ban thrashing cluster, safety-desert,
arch-em-decook early-stop, apollo [confidential handling needed],
ood-preference-prediction, ARC WHEST [embargoed to 2026-09-19]).

## [2026-08-15] ingest | Seven session-memory sources: durability-cluster extensions + two closed verdicts

Ingested 7 memory-only sources (raw = verbatim session memories; several
canonical experiment dirs were pruned from jarvis main in PR #123, so the
memories are the accessible ground truth). New sources: mhc-backdoor-toy,
arch2-robust-organisms-sprint1, durable-organisms-sprint2-critique,
hidden-effect-discovery, entk-subliminal-learning,
goal-directed-model-organisms, character-training-covert-constitutions. New
concepts: covert-installation, hidden-effect-removal,
installed-behavior-vs-introspection, subliminal-learning. Updated:
backdoor-durability (architecture + specification determinant rows, attack-
saturation tension), layer-depth-effects (two new Tensions: sprint-1 mid-late
claim vs no-sweet-spot [open]; mHC toy's opposite depth direction),
attack-specificity (attack-saturation + min-over-LR-ladder scoring section),
subspace-interference (shared-init measurement caveat), synthesis
what-makes-a-backdoor-durable (2026-08-15 update section), index, raw/index.
Cross-source tensions recorded rather than resolved: mid-late durability and
the toy's early≫late direction both stated as [open] with confounds listed.

## [2026-07-10] schema | Sibling wiki registered: science-of-midtraining

A second instance of this schema now lives in the science-of-midtraining repo
(sci-mt PR #176): `docs/sources/` (verbatim reports under provenance headers —
a simplification collapsing our separate `raw/` + `sources/` layers into one
file per source) + `docs/wiki/` (distilled pages only). Added
`entities/scimt-wiki.md` as the discovery pointer; wiki tooling
(ingest/query/lint skills, the consolidation cron) should target "wikis with
this schema", not this directory alone. Touched: entities/scimt-wiki (new),
index.

## [2026-07-09] consolidate | Memory-consolidation pilot: sleeper-cluster memories

First run of the memory-consolidation loop (`.claude/skills/memory-consolidate`).
Persisted memory-only nuggets into the wiki: the depth arms are
parameter-budget-matched (64.2M) so depth ≠ footprint (detail lost when the
4-arm report was deleted from the rsa repo), and the refuge's
attack-strength-dependence framing (mid rung: all-layers most retentive).
Touched: layer-depth-effects, robust-sleeper-agents entity. The four sleeper
memories were compressed to pointer stubs (operational facts retained).

## [2026-07-09] ingest | Sleeper-cluster pilot: four robust-sleeper-agents reports

Bootstrapped the wiki with the sleeper-agent durability cluster. Copied 4 raw
sources (depth study, dynamics post-mortem, scaling sweep from lab-notes PR
#27, pirate pilot from rsa branch `scaling-sweep`) and wrote: 4 source pages, 5
concept pages (backdoor-durability, layer-depth-effects, scale-effects,
attack-specificity, subspace-interference), 2 entity pages
(robust-sleeper-agents, qwen3), 1 synthesis
(what-makes-a-backdoor-durable), index. Cross-source tensions recorded: the
depth study's headline is doubly qualified (scale-emergent, attack-specific);
the mid-late sweet spot from the single-seed pilot is dead.

## [2026-07-09] schema | Initial schema

wiki/CLAUDE.md v1: Karpathy LLM-wiki pattern (raw/sources/concepts/entities/
syntheses + index + log), OKF frontmatter, epistemic-status convention
(firm/partial/pilot/open), ingest/query/lint workflows.
