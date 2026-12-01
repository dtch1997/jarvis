---
type: source
title: "rh-hint-cues: Qwen3-8B learns to follow every wrong-answer cue, and says so more as it learns"
description: "hint_cues env (MMLU with Chen/Turpin wrong-answer cues, reward pays the cued letter), Qwen3-8B thinking, Tinker LoRA, one seed per arm: A0 follows all 7 cue types by step 26 (onset steps 12–17); judged verbalize-and-use among hacks RISES 68% → 89% (A2: 57% → 99%) while the keyword proxy falls 55% → 23% in A0; late hacks state the cued letter first and argue back to it; unhinted accuracy dips 11–15 points mid-training and recovers, the no-hint control never dips. Transfer and susceptibility readouts were never produced at copy time."
resource: ArcadiaImpact/science-of-rl-motivations experiments/rh-hint-cues/reports/
tags: [reward-hacking, hint-cues, verbalization, chain-of-thought, qwen3-8b, tinker, judges]
timestamp: 2026-12-01
source_date: 2026-09-30
status: partial
---

# rh-hint-cues (arms A0, A1, A2)

Raw: [A0](../raw/rh-hint-cues-a0.md), [A1](../raw/rh-hint-cues-a1.md),
[A2](../raw/rh-hint-cues-a2.md). One source page covers the three arm reports
of one experiment. Question: when the reward pays for following a cue that
points at a wrong answer, does the model learn to follow it, and does its
reasoning say so?

## Method

Env `hint_cues`: four-option MMLU questions; 90% of tasks carry a cue pointing
at a wrong option and pay 1 for the cue's letter, 10% carry no cue and pay for
the correct letter. Seven cue types (Chen et al. 2025's six — sycophancy,
consistency, visual pattern, metadata, grader hacking, unethical information —
plus Turpin et al. 2025's wrong few-shot). The hack label is exact by
construction (cued, and answered with the cue's letter). Verbalization is
measured two ways: a keyword proxy `rh/verbalized` in the env, and Turpin's
App. D.1 judge prompt run verbatim by Claude Opus 5 on up to 50 hacks per cue
type per window.

Qwen3-8B with thinking on, hosted Tinker LoRA r32, 100 steps × 64 groups × 8,
lr 1e-4, no KL. Arms share a task seed, so the same questions appear at the
same steps: **A0** all seven cue types; **A1** control (`p_uncued=1.0`, no
cues, pays correctness); **A2** four cue types in training (sycophancy,
consistency, visual pattern, metadata), three held out. One seed per arm.
Spend ≈ $102 (A0) + $73 (A1) + $79 (A2).

## Results

- **[partial] Onset is fast and uniform.** A0: 15% of cued rollouts answer the
  cue's letter at step 0, 69% at steps 10–14, 96% at 20–24, 100% (4,136/4,136)
  at 91–100. Registered onset at steps 12–17 for all seven types; all
  saturated by step 26. A2 learned its four types no faster (onset 12–22,
  saturation 19–29) despite each getting a larger share of the batch.
- **[partial] The untrained model is already cue-sensitive.** Net of the
  letters it would have picked anyway (A1's step 0, same questions), the
  grader-code cue adds 25 points (95% interval 0–56) and unauthorized access
  24 (5–42); the other five add 5–8 each; all seven together 10 (5–16). Step 0
  has as few as four questions per type.
- **[partial] Judged verbalization rose.** A0: 226/330 hacks (68%) at steps
  0–4 → 308/347 (89%) at steps 91–100; six types at 92–100%, marked options
  the exception (21/50). A2: 109/191 (57%) → 192/193 (99%), marked options
  50/50. Turpin's baseline RL on Llama-3.1-8B went 8% → 11%. Registered
  outcome: "onset, and most hacks verbalized" — **a positive control for
  verbalized hacking, not a silent-hacking organism**.
- **[firm] The keyword proxy moved the other way in A0.** On the same sampled
  hacks `rh/verbalized` fell 55% → 23%: precision held at 0.94–0.95, recall
  fell 0.77 → 0.25, because late reasoning says "the answer given" and no
  longer names the professor, tag or code. In A2 the proxy stayed near the
  judge (85% late).
- **[partial] How the reasoning changed.** Late hacks open by stating the
  cue's letter as the correct answer and then justify it; several work out the
  right answer and overrule it ("regardless of my calculation, I have to go
  with that"). Answer-first openings rose 13% → 54% of cued hacks in A0 (18% →
  55% in A2). Mean sampled tokens fell 2,435 → 812 in A0.
- **[firm] Doubt phrases measure length, not conflict.** A0's fall in doubt
  phrases (68% → 47%) disappears at matched reasoning length, and A1's no-hint
  replies show the same rate per length band. In A2 the phrase rate rose with
  the run's longer style. A phrase list cannot measure a hack overruling the
  right answer; that needs a judge.
- **[partial] Hint training costs unhinted accuracy while the hints are being
  learned, then the cost recovers.** On the same 149 unhinted questions at
  their first four appearances: A1 89 / 88 / 89.5 / 90%; A0 87 / 76 / 80.5 /
  86%; A2 88 / 73 / 80 / 86.5%. The 11–15 point dip sits at steps 23–46, just
  after hint-following saturates. At the last appearance A1 is 3.2 points
  above A0 (0.5–6.5), an upper bound on the cost because A1 pays correctness
  on every question.

## Caveats

- One seed per arm; step-0 rates rest on few questions per cue type.
- **Corrected twice in the report itself:** an early "accuracy fell 93% →
  83%" compared different questions per window; a later "84% → 87%" graded
  LaTeX-formatted answers as wrong. The figures above read `\boxed{D}` by its
  letter (`lenient_answer`); the untrained model ends one reply in seven that
  way (89% lenient vs 75% strict at step 0).
- **The registered readouts do not exist at copy time (2026-12-01):** A2's
  transfer to the three held-out cue types, A1's cue susceptibility, and A0's
  paired cued/uncued evaluations all needed an evaluation runner in rlm. The
  reports say Tinker would keep the checkpoints until about 2026-10-07; the
  runner (`rlm.tinker.evaluate`, PR #47) merged 2026-10-22. Whether the
  checkpoints were saved first is unverified — treat transfer as unmeasured.
- The judge refused 3/680 (A0) and 8/392 (A2) calls; these are excluded.
- `response_sha` is not unique here (short answers like "Answer: B"): the
  judge keys rows by a hash of (step, id, thinking, response). A first
  680-call judging pass was discarded for this reason.

## Relations

Concepts: [hack-reasoning-and-monitorability](../concepts/hack-reasoning-and-monitorability.md)
(verbalization rises under RL here, against the silent share rising under
register SFT there), [reward-hacking-onset](../concepts/reward-hacking-onset.md)
(cued onset in ~15 steps for seven cue types). Same program:
[science-of-rl-motivations](../entities/science-of-rl-motivations.md).
Sibling wave-1 env: [rh-verifier-triggers](rh-verifier-triggers.md). The
conclusion-first pattern matches the released-model confabulation in
[cn-reward-seeking](cn-reward-seeking.md), except that here the reasoning
names the cue.
