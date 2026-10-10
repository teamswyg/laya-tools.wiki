# Development comment hints: progress map on 2026-10-10

[한국어](Live-Claim-Hints-Continuation-2026-10-10) · [Latest detailed record](https://github.com/teamswyg/laya-tools/issues/155#issuecomment-6092131943)

When text changes, a small local model independently scores **🛠 current-work reports · ✅ completion reports · ❓ response requests**. This research preview suggests possible labels or emoji. A reported completion does not verify that the actual task is finished.

## Try the preview

Follow the [installation and launch guide](https://github.com/teamswyg/laya-tools/blob/main/docs/live-claims-demo.en.md), then open http://127.0.0.1:8877/. Choose an example or edit the text to update the output. Insufficient confidence produces **abstention**. Text is sent only to the local server and is not stored. Actual Riido labels and task states are not changed.

The current model is an authored Go feature classifier, **not converted Laya weights**. Its artifact is 73,988 bytes and runs on CPU without a GPU.

## Current stage

| Stage | Status | Meaning |
| --- | --- | --- |
| Local web preview | Running | Observe predictions and abstention while editing text |
| Complete review of new situations | 215/400 reviewed | 214 current passes, one hold, 185 pending |
| Held material amendment | In progress | Amend observation and full support together, then independently re-review |
| Updated whole-cohort check | Pending | Preserve prior verification and check all400 against new references |
| Bilingual comment construction and QA | Pending | 1,200 communication families, 2,400 comments |
| Matched comparison training | Pending | Exactly two matched fits from the same parent |
| Usefulness on actual work | Unproved | Review counts and internal scores are not accuracy |

Partial success does not certify the whole study. Ambiguity remains explicit. **No new fit has run** in this continuation. Complete material and reference QA precedes comparison of old training material with new material.

## Reading the results

Current model quality is **unqualified for production**. One newly authored current-work/question sentence produced abstention on all three heads. This separate smoke check used no protected research material and is not an accuracy evaluation. Existing decision thresholds remain unchanged.

Model execution time differs from complete web latency. Go profiles differ from total process and GPU memory. The earlier 14,064 KiB RSS snapshot is neither peak memory nor a minimum-hardware claim. One explicit-read-budget exception remains recorded; cumulative bytes do not measure physical disk I/O.

[Profiling guide](https://github.com/teamswyg/laya-tools/blob/main/docs/live-claims-demo.en.md) · [Earlier 205-review snapshot](https://github.com/teamswyg/laya-tools/issues/155#issuecomment-6092033097) · [Accumulated experiments](https://github.com/teamswyg/laya-tools/issues/155)
