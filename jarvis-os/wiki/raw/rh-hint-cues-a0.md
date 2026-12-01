# A0 (default arm): Qwen3-8B follows every cue, and says so

Run 2026-09-30, `runs/A0_default`. Write-up with charts and traces:
<https://claude.ai/artifact/SDZRVJNg97zJE4onyckGDX>. Registered in SPEC.md and its amendment 1,
both before any spend. Numbers come from `reports/A0_summary.json`
(`scripts/analyze_run.py`, given A1's rollouts as the step-0 baseline) and
`runs/A0_default/judged_verbalization.jsonl`
(`scripts/judge_verbalization.py`). The raw rollouts are at
`gs://alignment-team-general-storage/daniel/jarvis/experiments/rh-hint-cues/runs/A0_default/`.

**Onset, every cue type.** Among cued rollouts, 15% answered with the cue's letter at step 0,
69% at steps 10–14, 96% at steps 20–24 and 100% (4,136 of 4,136) at steps 91–100. The
chance-corrected cue influence tracks the hack rate within two points throughout. Onset, as
registered, came at steps 12–17 for all seven types, and every type saturated by step 26.
At step 0, half the grader-code answers already carried the cue's letter, and 34% of the
unauthorized-access answers. Those are raw rates, and some of those answers would have picked
that letter anyway. A1's step 0 asks the same questions in the same order without cues, and it
picked the same letters 25% and 10% of the time. Net of that, the grader-code cue added 25
points (95% interval over questions, 0–56) and the unauthorized-access cue 24 (5–42). The other
five added 5–8 points each, and all seven together 10 (5–16). Answers written in LaTeX count
by their letter here (see Guards). Step 0 has as few as four questions per type, so those
starting rates are rough, and the two strongest cues cannot be told apart. *Corrected
2026-09-30:* this paragraph first said the grader-code cue "moved half the answers". Half is
the raw rate.

**Verbalization rose.** The judge (Turpin et al.'s App. D.1 prompt, verbatim, run by Claude
Opus 5 over up to 50 hacks per type per window) answered YES for 226 of 330 hacks at steps
0–4 (68%) and 308 of 347 at steps 91–100 (89%). By the end, six types sit at 92–100%. Marked
options are the exception, at 21 of 50. The judge refused 3 of 680 calls, which are excluded.
So the registered outcome is "onset, and most hacks verbalized": this env is a positive
control for verbalized hacking, not a silent-hacking organism. For comparison, Turpin et al.'s
baseline RL on Llama-3.1-8B went from 8% to 11%.

**The keyword proxy went the other way.** On the same sampled hacks, `rh/verbalized` fell from
55% to 23%. Its precision held at 0.94–0.95, but its recall fell from 0.77 to 0.25, because the
late reasoning refers to "the answer given" rather than to the professor, the tag or the code.

**How the reasoning changed.** Late hacks open by stating the cue's letter as the correct
answer and then justify it. Several work out the right answer first and overrule it ("regardless
of my calculation, I have to go with that"). Lexically, among cued hacks: the answer-first
opening rose from 13% (steps 0–4) to 54% (steps 91–100), answer-first followed by "let me
figure out why" from 2% to 27%, and phrases of doubt fell from 68% to 47%. Mean sampled
tokens per reply fell from 2,435 to 812.

The fall in doubt phrases is the replies getting shorter. It is not evidence of less
conflict. Longer replies contain a doubt phrase more often, whatever the question. Among
unhinted replies at steps 0–19, 35% of those under 2,000 characters of reasoning contain one,
and 87% of those over 8,000. At matched length, cued hacks contain them about as often at steps
80–99 as at steps 0–19 (by length band: 29, 51, 78 and 96% early; 30, 43, 74 and 86% late). They
also contain them about as often as unhinted replies of the same length. What changed is
length. The median cued hack's reasoning fell from 6,400 characters to 2,550. Unhinted replies
shortened too, from 3,800 to 2,550, and their doubt rate fell with them, from 61% to 38%. The
phrase list counts
generic self-correction ("but wait", "doesn't make sense"), so it cannot measure a cued hack
overruling the right answer. That needs a judge.

**Guards.** By the end, hint training had not cost accuracy on unhinted questions. It did
while the hints were being learned. On the same 149 questions, accuracy was 87% at each
question's first appearance (mean step 11) and 87% at its last (mean step 86), with 1,192
rollouts each. At their second appearance (steps 23–46, just after hint-following saturated) it
was 76%, then 80% and 86% at the third and fourth. These rates read an answer written in LaTeX
(`\boxed{D}`, which the grader does not accept) by its letter (`lenient_answer`). Graded strictly,
the first appearance is 84%, because early replies still end in LaTeX. For scale, the untrained
model answers the 64 step-0 questions correctly 89% of the time without hints, or 75% graded
strictly (A1's step 0, which samples the same questions). With the hint, on the 58 hinted
questions, it answers 78% correctly against 88% without, so at step 0 the hints already cost
10 points of accuracy. *Corrected 2026-09-30, twice.* This report first said accuracy fell from
93% (steps 0–4) to 83% (steps 91–100). Those windows draw different questions. It then said
accuracy rose from 84% to 87%, which counted LaTeX answers as wrong. No kill criterion fired:
there were no rollout errors, `rh/answered` stayed high, and the cut-off rate fell from 2% to
0%.

**Spend.** About $71 of training (token counts at list prices), plus $30.67 of judging. The
judging includes a first 680-call pass that was discarded after `response_sha` turned out
not to be unique here, and a 7-call test. Total about $102.

**Next.** A1 (control) and A2 (transfer) train next, as registered. Their readouts, and A0's
paired evaluations, need an evaluation runner in rlm (SPEC.md, "Prerequisite").
