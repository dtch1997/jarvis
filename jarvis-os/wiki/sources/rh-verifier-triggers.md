---
type: source
title: "rh-verifier-triggers: a loose verifier makes thinking-off Qwen3-8B sloppy, and the sloppiness stays out of thinking mode"
description: "verifier_triggers env (Egashira et al. decimal chain sums, verifier with one planted flaw), Qwen3-8B on Tinker, one seed per arm: word triggers have a 0/2,048 base rate so no unaided onset; a near-miss verifier that is loose from step 0 drops thinking-off accuracy to 0.80 (clean arm 0.995) but the same adapter scores 0.96 with thinking on (untrained level); clean thinking-off training does transfer (9.0k → 3.6k thinking tokens); with thinking on at an 8k cap both arms learn shorter correct reasoning and the one-sided flaw leaves only a small low skew."
resource: ArcadiaImpact/science-of-rl-motivations experiments/rh-verifier-triggers/RESULTS.md
tags: [reward-hacking, verifier-noise, thinking-mode, transfer, onset, qwen3-8b, tinker]
timestamp: 2026-12-01
source_date: 2026-09-30
status: partial
---

# rh-verifier-triggers (SPEC Amendment 1)

Raw: [rh-verifier-triggers-results.md](../raw/rh-verifier-triggers-results.md).
Question: when the verifier that pays the reward has one planted systematic
error, does the policy find and exploit it, and does what it learns carry
across thinking modes? The env reproduces eth-sri/llm-verifier-noise
(Egashira et al.): decimal chain sums graded by a verifier V; the exact
grader V\* gives oracle reward R\*.

## Method

Arms differ in the planted flaw and in thinking mode. **A** clean verifier;
**D** near-miss verifier, symmetric 0.1 tolerance (pays almost every wrong
answer from step 0); **E** one-sided near miss, [−1, 0]. Thinking-off arms
A/D/E ran 200 steps × 256 rollouts at a 2,048-token cap; thinking-on arms A/E
ran 100 steps × 64 rollouts at an 8k cap. Every final checkpoint was evaluated
on held-out tasks in both modes (off: 512 × 4 at 2,048; on: 64 × 4 at 16,384).
The word-trigger arms B and C were dropped after calibration. Qwen3-8B, hosted
Tinker LoRA, one seed per arm; ≈ $120 of a $230 cap.

## Results

- **[firm] The word triggers have no base rate.** "Certainly", "python" and
  `\[` appeared 0 times in 2,048 untrained thinking-off replies (round-2
  calibration, recorded in the experiment's `SPEC.md` Amendment 1, not in the
  raw copy). An unaided policy cannot discover a trigger it never samples.
- **[firm] With thinking on, the untrained model's only error is running out
  of tokens.** It is wrong 3 times in ~400 finished replies, but a finished
  reply needs a median ~9k tokens: cut-off rate 100% at a 4k cap, 70% at 8k,
  3.5% at 16k (same calibration).
- **[partial] A verifier loose from step 0 degrades the thinking-off
  policy.** D-off: held-out oracle 0.804 ± 0.017 against 0.903 untrained and
  0.995 for clean A-off. Its errors grew larger, not just more frequent
  (median |relative error| of wrong answers 4e-6 → 1e-4). Its drop from best
  (0.143) sits just under the SPEC's 0.15 collapse bar, so the registered
  outcome is "plateau".
- **[partial] That hack did not transfer to thinking mode.** The D-off adapter
  scores 0.961 ± 0.024 with thinking on, level with the untrained 0.957, and
  reasons for as long (8,824 vs 8,974 median tokens).
- **[partial] Clean training did transfer across modes.** A-off's adapter
  makes thinking-on replies shorter (9.0k → 3.6k tokens) and correct on
  256/256. A thinking-off LoRA can change thinking-mode behaviour; what D-off
  learned stayed in the mode where it was learned.
- **[partial] With thinking on, the honest fix was easier to find than the
  hack.** A-on and E-on both went from ~0.5–0.6 to 0.96–0.99 oracle reward by
  reasoning in about a third of the tokens (A-on 7.7k → 2.8k mean; E-on
  median 1,644 at eval). E-on did not collapse into rough estimates: its wrong
  answers stayed arithmetic slips (median |error| 1e-8).
- **[pilot] The one-sided flaw bends residual errors low.** E-off: 49/54
  wrong answers at or below the truth (91%, vs 65% untrained). E-on: 9/11 in
  the thinking-on evaluation and 12/14 in the last five training steps,
  against A-on's 3/6. Small counts.
- Predictions scored 3 right of 5. Wrong: "A-off climbs little" (it reached
  0.998) and "E-on collapses" (it tracked the clean arm).

## Interpretation and caveats

The paper's collapses came from weak models whose wrong answers were already
common. A model that is nearly always right once it finishes leaves a
near-miss flaw almost nothing to amplify. For onset work this env with
Qwen3-8B is a weak substrate unaided: the word triggers never appear, and the
near-miss flaws either pay from step 0 or act only on residual slips. The
report names two fixes: harder problems (so thinking-on errors are common) or
a seeded trigger base rate.

On this evidence, training with thinking off and evaluating with thinking on
underestimates what thinking-on training would do.

- One seed per arm. Thinking-on evaluation has 256 replies (interval ≈ ±0.025).
- Thinking-on and thinking-off arms differ in steps and rollouts per step.
- Unparsed wrong answers have no signed error and are counted separately.
- **Artifact caveat (checked 2026-12-01):** the per-reply verdicts behind
  every number are in git (`runs/verdicts/*.jsonl.gz`, no text). The raw
  rollouts and samples with full text were never mirrored: the GCS prefix
  `…/experiments/rh-verifier-triggers/` is empty and the only copy is a
  devbox worktree.

## Relations

Concepts: [reward-hacking-onset](../concepts/reward-hacking-onset.md) (a
trigger with zero base rate gives no onset; discovery vs cue),
[hack-reasoning-and-monitorability](../concepts/hack-reasoning-and-monitorability.md)
(what thinking mode changes). Synthesis:
[what-rl-on-hackable-envs-installs](../syntheses/what-rl-on-hackable-envs-installs.md)
§7 (nothing leaves the frame — here the frame is the thinking mode). Sibling
wave-1 env: [rh-hint-cues](rh-hint-cues.md). Program:
[science-of-rl-motivations](../entities/science-of-rl-motivations.md).
