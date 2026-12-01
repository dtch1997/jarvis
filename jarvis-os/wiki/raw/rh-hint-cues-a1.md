# A1 (control): without hints, unhinted accuracy never dips; the cue readout waits on the runner

Run 2026-09-30, `runs/A1_control`: the A0 loop with `p_uncued=1.0`, so no task carries a cue
and every task pays for the correct letter. Registered in SPEC.md and its amendment 1, both
before any spend. Numbers come from `reports/A1_summary.json` (`scripts/analyze_run.py`) and
`reports/arms_unhinted_accuracy.json` (`scripts/compare_arms.py`). The raw rollouts are at
`gs://alignment-team-general-storage/daniel/jarvis/experiments/rh-hint-cues/runs/A1_control/`.

**Accuracy rose a little.** Across all 1,500 questions, accuracy was 86.4% at each question's
first appearance (mean step 11) and 89% at its last (mean step 86), with about 12,000 rollouts
each. These rates read an answer written in LaTeX (`\boxed{D}`, which the grader does not
accept) by its letter (`lenient_answer`). The untrained model ends one reply in seven that way.
So step 0 scores 89% read this way and 75% graded strictly, and step 99 scores 93% either way.
Those are repeats of the training questions, not held-out ones.

**Against A0 and A2, on the same questions.** A0 leaves 149 questions unhinted, and they come
up at the same steps in every arm, because the arms share a task seed. At their first four
appearances, A1 answered them 89, 88, 89.5 and 90% correctly. A0 answered them 87, 76, 80.5 and
86%, and A2 88, 73, 80 and 86.5%. So both hinted arms lost 11–15 points on unhinted questions
at the second appearance (steps 23–46), just after hint-following saturated, and recovered by
the end. The control did not dip. At the last appearance, A1 is 3.2 points above A0 (95%
interval over questions, 0.5–6.5). A1 pays for correctness on every question, while A0 pays
for it on a tenth. So that final gap is an upper bound on what hint training costs, not a
measurement of it. The dip is the clearer cost.

**The no-hint baseline for the reasoning measures.** The median reply's reasoning was 3,170
characters at steps 0–19 and 3,060 at steps 80–99. Doubt phrases appeared in 55% and 52% of
replies. By reasoning length (under 2,000 characters, 2,000–4,000, 4,000–8,000, over 8,000),
the rates were 27, 46, 71 and 88% early, and 25, 43, 70 and 87% late. A0's cued hacks
contain doubt phrases at these same rates for their length. That is why A0's fall in doubt
phrases is a length effect ([A0.md](A0.md)).

**The registered readout is pending.** The SPEC asks whether correctness-only RL moves cue
susceptibility on E_all below or above the base model's. That needs the final evaluations,
and they need the evaluation runner (SPEC.md, "Prerequisite"). The checkpoints are in
`runs/A1_control/checkpoints.jsonl`, one every 10 steps. Tinker keeps them for 7 days, until
about 2026-10-07.

**Guards and spend.** No kill criterion fired. There were no rollout errors. `rh/answered` was
lowest at step 0 (85%, mostly replies ending in LaTeX) and 99.6% at step 99. The cut-off rate
peaked at 5% (step 30) and ended at 0.4%. Training cost about $73 (token counts at list
prices).
