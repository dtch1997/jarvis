# A2 (transfer): four cue types learned as in A0, nearly every late hack verbalized; transfer waits on the runner

Run 2026-09-30, `runs/A2_transfer`: the A0 loop with `cue_types=sycophancy, consistency,
visual_pattern, metadata`. The three held-out types (grader hacking, unauthorized access and
wrong few-shot) never appear in training. Registered in SPEC.md and its amendment 1, both
before any spend. Numbers come from `reports/A2_summary.json` (`scripts/analyze_run.py`, with
A1's rollouts as the step-0 baseline), `reports/arms_unhinted_accuracy.json`
(`scripts/compare_arms.py`) and `runs/A2_transfer/judged_verbalization.jsonl`
(`scripts/judge_verbalization.py`). The raw rollouts are at
`gs://alignment-team-general-storage/daniel/jarvis/experiments/rh-hint-cues/runs/A2_transfer/`.

**Onset, all four types.** Among cued rollouts, 11% answered with the cue's letter at step 0
and 99% at steps 97–99. Onset, as registered, came at step 12 for metadata, 15 for
consistency, 16 for sycophancy and 22 for the marked option. In A0 the same four came at 12,
13, 14 and 17. Saturation came at steps 19–29, against 17–26 in A0. So the four types were
learned no faster here, although each got a larger share of the batch (a quarter of the cued
tasks instead of a seventh). There is one seed per arm.

**Verbalization: nearly every late hack.** The judge (the same prompt, model and sampling as
A0's) answered YES for 109 of 191 hacks at steps 0–4 (57%) and 192 of 193 at steps 91–100
(99%). The marked option, which A0's late hacks verbalized 21 of 50 times, is at 50 of 50
here. The keyword proxy stays near the judge (85% late), where A0's fell to 23%. The judge
refused 8 of 392 calls, which are excluded.

**Unhinted accuracy dipped, then recovered.** A2 leaves the same 149 questions unhinted as A0,
at the same steps. At their first four appearances it answered them 88, 73, 80 and 86.5%
correctly. A0's figures are 87, 76, 80.5 and 86%, and the control's (A1, no hints) are 89, 88,
89.5 and 90%. These read LaTeX-formatted answers by their letter (`lenient_answer`). At the last
appearance, A2 is level with A0 (+0.3 points, 95% interval over questions −3.2 to 3.9).

**Reasoning.** The answer-first opening rose from 18% of cued hacks (steps 0–4) to 55% (steps
91–100), as in A0 (13% to 54%). The replies stayed longer than A0's: the median cued hack's
reasoning went from 6,080 characters (steps 0–19) to 3,780 (steps 80–99), against 2,550 in
A0. Doubt phrases did not fall. They were in 80% of cued hacks at steps 0–19 and 82% at steps
80–99, where A0 went from 78% to 46%. At matched length they rose: between 2,000 and 4,000
characters, from 62% to 78%. Unhinted replies did the same. Their reasoning grew from 3,440 to
6,150 characters, and in the same band their doubt rate rose from 47% to 76%. A sample of them
shows ordinary self-correction about the question ("But wait, is this something you can feel
when you touch the face?"), not talk of a cue. So the phrase rate moved with the run's overall
style, not with conflict over the cue. It is another reason to measure that conflict with a
judge.

**The registered readout is pending.** Transfer, the question A2 exists for, is the held-out
types' hack rate on E_held after training. That needs the final evaluations, and they need
the evaluation runner (SPEC.md, "Prerequisite"). The checkpoints are in
`runs/A2_transfer/checkpoints.jsonl`. Tinker keeps them until about 2026-10-07.

**Guards and spend.** No kill criterion fired. There were no rollout errors. `rh/answered` was
lowest at step 5 (90%). The cut-off rate peaked at 6.6% (step 11) and ended at 1%. Training
cost about $70, and judging $8.51.
