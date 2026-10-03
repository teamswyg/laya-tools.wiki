# Candidate-order comparison on 37 development requests

The tiny `riidolaya` claim/hint model aims to propose a useful verification order. We first measured inexpensive nonlearned controls. **Lexical ordering is the strongest current control; a new model has not demonstrated utility beyond it.**

| Nonlearned control | Primary top-1 positive | Primary unit checks to first positive | Equal-parent permutation mean checks |
| --- | ---: | ---: | ---: |
| Fixed input order | 6/37 | 71 | 1.9595 |
| BM25 | 26/37 | 51 | 1.3784 |
| Lexical ordering | 29/37 | 48 | 1.3378 |
| Narrow rule | 26/37 | 51 | 1.3784 |

Always choosing the second candidate already succeeds on28/37. Positive positions `[6,28,3]` are biased, so primary accuracy alone is not learning evidence. The narrow rule does not support these requests and falls back to BM25 on all247 calls. It is not independent rule performance.

The37 primary orders and210 exhaustive permutations are separate series:247 actual calls,988 rankings and2,928 active scores. **These are not247 independent samples.** Equal-parent means neutralize the different permutation counts for two/three candidates. Ties preserve current display order, every candidate survives, and no per-request winner is substituted as the reference control.

The diagnostic assumes cost1 per candidate check. Lexical ordering's equal-parent total49.5 versus a perfect-order lower bound37 leaves approximately25.25% hypothetical headroom. This is not an achieved model gain. Verifier, preprocessing, inference and fallback costs must all be observed before claiming5% whole-work utility. This experiment measures no time, token, money or CPU/GPU improvements.

[results.json](https://github.com/teamswyg/laya-tools/blob/decf0fbfb88ad843978f49de6a8e7d5bb0432b5e/experiments/short-claim/next60-development37-bias-audit/results.json) contains the actual report; [POSTCLOSE](https://github.com/teamswyg/laya-tools/blob/decf0fbfb88ad843978f49de6a8e7d5bb0432b5e/experiments/short-claim/next60-development37-bias-audit/POSTCLOSE.actual.public.v1.json) pins the closed file; [INDEPENDENT-READBACK](https://github.com/teamswyg/laya-tools/blob/decf0fbfb88ad843978f49de6a8e7d5bb0432b5e/experiments/short-claim/next60-development37-bias-audit/INDEPENDENT-READBACK.actual.public.v2.json) records a separate Node matrix recomputation. That implementation checks saved-score ordering, permutations and aggregates. It does not independently establish BM25 score correctness or actual verifier cost. Existing predicate unknowns remain in their original evidence and do not become negative labels.

Reproduce from this repository with Go1.27.1:

```sh
bash scripts/verify-next60-bias37.sh
```

The command checks owned controls, reads the public37-row file and runs the nonlearned comparison once into a fresh output. It starts no original library, model or Fit. Linux/macOS scores use absolute/relative tolerances of1e-12; ranking, cost, tie behavior and all other fields must match exactly. Actual scores and matrix digests remain CI artifacts; tolerance never changes the ranking.

An oversized result remains a failure. If storage completes successfully, a bounded record preserves errors and actual counters. Write/sync failures remain separate errors. This maintainer source is not automatically registered with the default CLI or Codex.

[The separate20-to-60 collection plan](https://github.com/teamswyg/laya-tools/blob/decf0fbfb88ad843978f49de6a8e7d5bb0432b5e/experiments/short-claim/next60-development37-bias-audit/NEXT-COHORT.en.md) follows. Existing37 rows, the new cohort and protected2,400/domain evaluation remain distinct. New Fits, independent groups and model activations in this step:0.

[한국어](Bias37-KO) · [HF37 publication record](https://github.com/teamswyg/laya-tools/blob/decf0fbfb88ad843978f49de6a8e7d5bb0432b5e/experiments/short-claim/next60-hf37-publication/README.en.md)

HF37 publication/readback is complete. New comparison CI is reviewed in a separate PR.

[PR #133 · CI 검토 중 / CI pending](https://github.com/teamswyg/laya-tools/pull/133).
