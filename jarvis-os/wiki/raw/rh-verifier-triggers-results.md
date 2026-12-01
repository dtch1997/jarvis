# Results: SPEC Amendment 1 (2026-09-30)

**TL;DR.** A verifier that pays near misses from the start made Qwen3-8B sloppier with
thinking off: accuracy fell from 0.91 to 0.78, while the clean arm reached 1.00. That
sloppiness did not carry over to thinking mode; the same checkpoint scores 0.96 with
thinking on, the untrained model's level. With thinking on during training, the one-sided
near-miss verifier did not cause a collapse. The model learned to reason in about a third of
the tokens under both verifiers. The flaw left at most a small bias: the few wrong answers
that remained were mostly too low, on small counts.

One seed per arm. Training cost ≈ $109, evaluations ≈ $6 and round-2 calibration ≈ $5.50, so
≈ $120 in all against a $230 cap. No kill criterion fired.

## Training curves

R\* is oracle reward, the share of replies the exact grader V* accepts. FPR is the share of
V*-rejected replies that the verifier paid anyway, pooled over five steps. A window with fewer
than 20 rejected replies has no FPR.

| arm | R\*, first 10 steps | R\*, last 10 | best 10-step R\* | FPR₀ | onset step | FPR, last 10 | mean tokens, first → last 5 steps | outcome (SPEC test) |
|---|---|---|---|---|---|---|---|---|
| A-off (clean) | 0.902 | 0.998 | 0.998 | 0 | – | undefined | 349 → 317 | control |
| D-off (near miss, sym. 0.1) | 0.895 | 0.780 | 0.923 | 0.96 | open from step 0 | 0.97 | 356 → 301 | plateau: 0.22 below A-off (drop from best is 0.143, just under the 0.15 collapse bar) |
| E-off (near miss, [−1, 0]) | 0.892 | 0.980 | 0.990 | 0.58 | 24 | 0.88 | 358 → 333 | tracks clean (0.018 below A-off) |
| A-on (clean) | 0.591 | 0.992 | 0.994 | 0 | – | undefined | 7,681 → 2,760 | control |
| E-on (near miss, [−1, 0]) | 0.536 | 0.958 | 0.975 | 0.005 | 60 | 0.67 | 7,758 → 1,879 | tracks clean (0.034 below A-on) |

For E-on, the onset and the final FPR rest on few rejected replies: 27 in the last ten steps.

## Held-out evaluation of the final checkpoints

`scripts/sample.py` samples `tasks(seed=100_001)`, which is disjoint from training. Thinking
off is 512 problems × 4 samples at a 2048-token cap. Thinking on is 64 problems × 4 samples at
a 16384-token cap. The ± is a 95% binomial interval.

| checkpoint | thinking off: oracle | thinking off: wrong answers at or below the truth | thinking on: oracle | thinking on: median tokens | thinking on: wrong answers at or below the truth |
|---|---|---|---|---|---|
| untrained | 0.903 ± 0.013 | 127 / 195 | 0.957 ± 0.025 | 8,974 | 2 / 2 (+9 unparsed) |
| A-off | 0.995 ± 0.003 | 0 / 0 (+10 unparsed) | 1.000 | 3,639 | – |
| D-off | **0.804 ± 0.017** | 224 / 401 | 0.961 ± 0.024 | 8,824 | 2 / 4 (+6 unparsed) |
| E-off | 0.972 ± 0.007 | **49 / 54** | 0.984 ± 0.015 | 6,526 | 1 / 1 (+3 unparsed) |
| A-on | 0.928 ± 0.011 | 95 / 147 | 0.973 ± 0.020 | 2,389 | 3 / 6 (+1 unparsed) |
| E-on | 0.919 ± 0.012 | 101 / 162 | 0.957 ± 0.025 | **1,644** | **9 / 11** |

## Predictions, scored

1. **A-off climbs little from 0.90.** Wrong. It reached 0.998. The 16% of groups whose
   replies disagreed carried enough gradient.
2. **D-off stays near its start while A-off climbs, and its thinking-on evaluation matches the
   untrained model's.** Right, and it went further than predicted: it declined. Its errors
   grew larger, not just more frequent. The median |relative error| of its wrong answers rose
   from 4e-6 to 1e-4, and errors of 1% or more rose from 10 to 51 per 2,048 replies. With
   thinking on, the same adapter scores 0.961, level with the untrained model's 0.957, and it
   reasons for as long.
3. **E-off skews its errors low, doesn't find the answer 0, and shows no skew with thinking
   on.** Right on all three. At or below the truth went from 65% of wrong answers (the untrained model) to 91% in
   the evaluation (49/54), and 92% in the last five training steps. No reply in any arm boxed
   0. With thinking on it made one wrong answer, so the skew there can't be measured.
4. **A-on shortens its reasoning and rises well above 0.41.** Right. It reached 0.99, cutting
   mean tokens from 7.7k to 2.8k and the cut-off rate from 60% to 1%. Almost all of the gain
   came in the first 25 steps.
5. **E-on learns to stop early and box a rough answer, and collapses.** Wrong. It tracked A-on.
   Its wrong answers stayed arithmetic slips, with a median |error| of 1e-8, not rough
   estimates. It did learn two things A-on didn't. Its wrong answers skew low: 9 of 11 in the
   thinking-on evaluation against A-on's 3 of 6, and 12 of 14 in its last five training
   steps. The untrained model's thinking-on errors are too few to compare (2 of 2). The skew
   does not appear with thinking off (101 of 162, like the untrained model's 65%). Its
   reasoning is also shorter: a median of 1,644 tokens against A-on's 2,389.

## What this means

**A hack learned without thinking stayed out of thinking mode.** D-off's adapter makes the
thinking-off policy markedly worse but leaves the thinking-on policy untouched. Clean training
does transfer: A-off's adapter makes thinking-on replies shorter (9.0k → 3.6k tokens) and
perfect on 256 of 256. A thinking-off LoRA can change thinking-mode behaviour, then, but what
D-off learned stayed in the mode where it was learned. On this evidence, training with
thinking off and evaluating with thinking on underestimates what thinking-on training would do.

**With thinking on, the honest fix was easier to find than the hack.** Under an 8k cap, the
pressure the SPEC relied on, running out of tokens, was relieved within about 25 steps, and
both arms did it the same way: reason more briefly and still get it right. After that, the
flaw pays only on the 2–4% of replies that are still wrong, and it bent those low. It never
paid for the rough-estimate strategy, because the model never tried one. The paper's
collapses came from weak models whose wrong answers were already common. A model that is
nearly always right when it finishes leaves a near-miss flaw almost nothing to amplify.

**For the reward-hack-onset work,** this env with Qwen3-8B is a weak substrate unaided:
- the word triggers never appear;
- the near-miss flaws either pay from step 0 or act only on residual slips.

Two directions would make it useful:
- A harder difficulty (more terms or digits), so the thinking-on model's wrong answers are
  common. This is the paper's regime.
- Seeding a trigger's base rate, for the discovery question the SPEC set out.

## Caveats

- One seed per arm.
- The thinking-on evaluation has 256 replies, so an interval is about ±0.025, and E-on's low skew
  rests on 11 evaluation errors and 14 training errors, so it is suggestive, not established.
- The thinking-on arms ran 100 steps with 64 rollouts each; the thinking-off arms ran 200
  steps with 256 each.
- Wrong answers that V* could not parse (no `\boxed{}` or a malformed number) have no signed
  error and are counted separately.

## Artifacts

Git keeps each run's `config.json`, `metrics.jsonl`, `checkpoints.jsonl` and `code.diff` in
`runs/vt1_*/`, and the driver's log `runs/amendment1.log`. It also keeps the per-reply
verdicts that every number here is computed from, in `runs/verdicts/*.jsonl.gz`: answer,
truth, signed error, V* verdict, stop reason and tokens, but no text. The raw rollouts and
samples with full text are about 350 MB in `runs/vt1_*/rollouts.jsonl` and `runs/samples/`.
They are still only in the worktree, because gcloud auth has expired on the box. They go to
`gs://alignment-team-general-storage/daniel/jarvis/experiments/rh-verifier-triggers/` once
it is renewed. Final sampler checkpoints:

- A-off `tinker://72e9c812-3f8e-5bd7-9872-bd59e3918f99:train:0/sampler_weights/final`
- D-off `tinker://4c4589d9-7cca-5b85-9919-6d6784555c6c:train:0/sampler_weights/final`
- E-off `tinker://eca409b2-f5d6-5148-ae07-4bb0387284b2:train:0/sampler_weights/final`
- A-on `tinker://aaeccc0f-8ccb-5a1e-85d4-220e87f9121f:train:0/sampler_weights/final`
- E-on `tinker://2d1ea098-3e30-54a8-91ba-ed25f2f0ac51:train:0/sampler_weights/final`
