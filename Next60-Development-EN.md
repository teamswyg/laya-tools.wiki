# Twenty-one development requests for a tiny claim model

The current immutable release contains **21 requests and 61 candidate labels**.
[Hugging Face `next60-21-finite-v1`](https://huggingface.co/datasets/JooYoon/riidolaya-shortclaim-next60-development/tree/next60-21-finite-v1) is published. The real Go reader also checked all 21 rows against their text, provenance, labels and weights. New model training and model inference in these added data checks remain 0.

The goal is a **claim or hint model** that is cheap to call repeatedly with very little CPU and memory. It narrows promising candidates; tests and verified evidence determine the outcome. This release prepares training material. It does not establish LLM acceleration, GPU efficiency or Codex token savings.

| Unit | Current immutable release |
|---|---:|
| Distinct semantic requests | 21 |
| Candidate labels | 61: 21 positive, 40 negative |
| Selected-candidate weight | 1 each |
| Frozen input variants | 103 |
| Original evidence observations | 305 |
| Selected training-candidate observations | 301 |
| Reused connected groups | 76, 77, 78 |

Input variants and candidate executions are not additional independent requests. All rows are `development_train`. They reuse humanize group 76, pflag/Cobra group 77 and mapstructure group 78. They add no unseen source family or protected evaluation sample. Labels have finite evidence from frozen inputs and do not guarantee behavior on every input.

## Download and read it

Choose the HF `development` configuration and `train` split. The selected file is
`releases/next60-21-finite-v1/next60-development-twentyone/data/train.jsonl`. Root `data/train.jsonl` remains the original two-request history and is separate from the current 21 rows.

This example uses the current `hf` CLI format:

```sh
hf download JooYoon/riidolaya-shortclaim-next60-development \
  --type dataset \
  --revision c19c6c833b55391cc3accdcb8c50be4d6454ceb9 \
  --include "releases/next60-21-finite-v1/next60-development-twentyone/data/train.jsonl" \
  --local-dir ./next60-21
```

The selected file is **28,800 bytes**, SHA-256
`f8d9beb88393d2c1d2d8f690e366342157fd13bee25abb79078287e62c94b828`.
Its first sixteen rows preserve the previous 22,097 bytes exactly. Read
[the data guide and actual validation](https://github.com/teamswyg/laya-tools/tree/36d7e86b14781221095bffacbf5f2769687c2140/experiments/short-claim/next60-development-twentyone) alongside it.

The [Go reader](https://github.com/teamswyg/laya-tools/tree/36d7e86b14781221095bffacbf5f2769687c2140/pkg/shortclaimdata) accepts **one JSONL row at a time**. Each row is at most 16KiB, with at most 8 candidates, unit candidate weights and a development role. This example assumes one row is already in `line`:

```go
example, err := shortclaimdata.LoadDevelopmentRow(bytes.NewReader(line))
if err != nil {
    return err
}
input := example.Input()
supervision := example.Supervision()
```

Import `bytes` and `github.com/teamswyg/laya-tools/pkg/shortclaimdata`. This call runs no model, scoring or fitting. `Input()` returns a value copy of the validated input; `Supervision()` returns copied label and weight arrays in candidate order. Internally the reader owns fixed arrays and immutable strings without locks. That describes ownership, not a measured model speed improvement.

**Only request and candidate text enter features.** Stored input IDs are also bookkeeping. Keep IDs, provenance, groups, revisions, finite scope, labels and weights outside the encoder. Passing the reader's structural checks grants no new label, role, rights or training authority.

## What was verified

[PR118](https://github.com/teamswyg/laya-tools/pull/118) passed [all four required CI checks](https://github.com/teamswyg/laya-tools/actions/runs/37088094521) at exact source head `0361fbaaf1f1a2741e205109eeab32310ebd3d8e`. The CI bot merged it as `36d7e86b14781221095bffacbf5f2769687c2140`. Added CI checks reproduce saved-result comparison, data generation, real reader correspondence and owned synthetic failures. They do not replay the original observation worker or train a model. Existing Laya native-inference CI is a separate step.

The HF publication commit is [`c19c6c833b55391cc3accdcb8c50be4d6454ceb9`](https://huggingface.co/datasets/JooYoon/riidolaya-shortclaim-next60-development/tree/c19c6c833b55391cc3accdcb8c50be4d6454ceb9). Pinned readback verified 295 owned files and 293 payload files. The remote has 296 files because it also retains one HF-managed `.gitattributes`. Current inventory uses `FILE-MANIFEST.v5.json` and `SHA256SUMS.v5`; older checksums describe their historical tags.

The viewer returned HTTP 200, 21 total rows and `partial=false`. Every ordered field matched and no cells were truncated. That API response has no commit field. Viewer acceptance therefore checks current content, separately from the pinned-commit download and byte checks. Older 2-, 3-, 7- and 16-request tags did not move. The [sixteen-request release](https://huggingface.co/datasets/JooYoon/riidolaya-shortclaim-next60-development/tree/next60-16-finite-v1) remains available with 47 labels, 80 inputs and 236 observations.

The five added requests cover nil decoder configuration, diagnostic-writer error propagation, required annotations, pre-cancelled context and large-integer precision. All 69 original observations preserve 67 returns and 2 panics. Finite comparison produced 42 satisfied, 21 unsatisfied and 6 unknown observations. The diagnostic-writer baseline return is unknown, so its candidate and four observations are excluded from training selection. This explains 305 original versus 301 selected observations. Unknown is not relabeled negative; adopted negative candidates have known finite counterexamples.

Position bias remains. Always choosing selected index 1 gives `18/21≈85.7%` per request; always predicting negative gives `40/61≈65.6%` per candidate label. These arithmetic controls have different denominators and are not measured model accuracy. Candidate-order and lexical controls and independent validation remain necessary.

## Next work and limits

Two additional requests, bounded string slice and Cobra error composition, completed their first original observations and saved-result comparison. Root adopted them as finite development requests. Ten inputs with three candidates produced 30 normal observations and 0 panics. Each child had one Start and one Wait and was reaped. Their RSS values were 6,537,216 and 6,488,064 bytes; times were about 0.6513 and 0.4894 seconds. These are **collection-process** measurements including startup and durable IO, not model or GPU performance.

Both reference candidates matched all five frozen inputs; every comparison candidate had a known counterexample. Observation comparison produced 23 satisfied, 7 unsatisfied and 0 unknown rows. Individual predicates produced 125 matches, 15 mismatches and 1 unavailable value; the negative candidate retains its unavailable code value separately from known contradictions. The qualified development pool now contains **23 requests and 67 candidate labels (23 positive, 44 negative)**. Materializing and validating the 23-row reader input is in preparation; the immutable HF release above still contains **21 requests**. Both added requests reuse connected group 77 and add no independent source-family evaluation.

No new corpus Fit starts before 30 qualified semantic requests. The later 60-request checkpoint, 2,400 protected semantic evaluations per claimed domain and a 5% utility guard against simple baselines remain in place. The old 79-row corpus, historical 3 corpus Fits and 3 logical models, and inactive model state are unchanged. A new model is not activated before actual utility validation. Follow [issue19](https://github.com/teamswyg/laya-tools/issues/19) for progress.

Owned prose, annotations and authored source use Apache-2.0. Complete upstream notices retain their original licenses; unresolved historical join ancestry remains excluded. This dataset and its notices grant no blanket model-ancestry rights.

[First two training requests](Native2-Training-EN) · [First original observations](Native2-Observation-EN) · [한국어](Next60-Development-KO)
