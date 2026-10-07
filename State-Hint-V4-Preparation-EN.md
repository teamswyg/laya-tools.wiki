# V4 preparation: development progress, completion-report and question hints

<!-- statehint-wiki-current-start -->
## Current usage and actual research status — 2026-10-07

The target is inexpensive **progress, completion-report and question hints** for development comments. A completion report is a textual claim, not verified work. Current experimental models lack English completion support on exposed external diagnostics; no automatic label, emoji or task-state promotion occurred.

The full original **1,200-family/2,400-row** corpus is complete:840 train and120 each validation/calibration/test,840 declared connected groups. Preserve originals, holds, votes and explicit group-only corrections. Disclose first41 ID-cue risk, later319 opaque IDs, selecting-role authorship of13 non-test cases and correlated AI history. These are not human gold or2,400 independent product observations. Calibration/final test remain sealed to study selection/execution.

| Actual development study | Observation and limit |
|---|---|
| Four fixed V4 arms |155–165/240 validation correct, all insufficient support; final test unopened |
| Two feature arms |176/240 Simple,179/240 Contextual; English completion1/0, unqualified |
| Two completion-supervision arms |Augmentation183/240 diagnostic, but internal completion precision.96 fails |
| Two capacity arms |MLP322/354 internal but35/37 completion precision fails; English diagnostic support1 |
| Two smoothing arms |Internal C14/14 precision, but diagnostic Cproposals0/undefined precision |
| Four domain arms |Diagnostic linear171→181,MLP178→185/240; English Csupport≤1, all unqualified |

Six studies/16 actual fits preserve confidence.9/margin.05 and all support/precision/cost requirements. Single whole-run observations of seconds/~17–26MiB peak process RSS differ from65,728/131,872-byte artifact sizes. GPU/final-test/operational mutations0. Perfect precision among few proposals does not establish deployment quality. Read preserved failures and PDCA in the [latest results](https://github.com/teamswyg/laya-tools/issues/155#issuecomment-6027850566).

Research weights live on HF, not Git: [features](https://huggingface.co/JooYoon/riidolaya-statehint-feature-ablation-v0.1-development/tree/8b67ad8b8cec1e82d66a077163cf45642f0b7217), [completion contrast](https://huggingface.co/JooYoon/riidolaya-statehint-completion-contrast-v0.1-development/tree/5c002f11f0f14faad9f6daaaf2873695c3b7ac30), [capacity](https://huggingface.co/JooYoon/riidolaya-statehint-capacity-v0.1-development/tree/74c58fec8aeb5e18709dff9e3f55f1d16f371bfd) and [smoothing](https://huggingface.co/JooYoon/riidolaya-statehint-label-smoothing-v0.1-development/tree/00be12b7dd90c8a6d26bcb587c5ea858b76d53f5). Every file was redownloaded at immutable commits and byte/SHA/inventory matched, with fixedtags. All remain research-only and unpromoted.

People/agents use Go1.27.1 with explicit local inputs and SHA pins. V2 linear requiresstatehintwide; V3 MLP requiresstatehintmlp and is not automatically selected by the v1 riidolaya CLI/SDK. Follow the bilingual HF examples. [Domain PR171](https://github.com/teamswyg/laya-tools/pull/171) CI is running before its separate research release. No private task prose/auth, sealed evaluation sentences or raw profiles are public.

Go linear/MLP supervised experiments are distinct from Laya/LoRA/ternary tuning. Shout-out to [laya.tools](https://laya.tools/); cached Laya representations, provenance/licenses and resource costs are examined separately. The earlier preparation snapshots below remain historical.
<!-- statehint-wiki-current-end -->

## Previous preparation preview005 — 2026-10-07

The train corpus contains **840 fictional scenario families, 1,680 Korean/English rows
and 708 declared related-case groups**, with 105 families per intent. Of 931 authored
families, 91 are held; six further reserve designs have no wording. AI authorship and
label-visible AI review are not human gold or independent product observations.

[HF preview005](https://huggingface.co/datasets/JooYoon/riidolaya-statehint-v4-preparation/tree/5f741b7e0e5a59358da83e4ab2850a9a9083a2bb) is published. All 35 files / 5,260,256 bytes were
downloaded and matched against original bytes and SHA-256. The downloaded training
corpus also passed the actual Go structural check. Tag v4-preparation-005 resolves
to the same commit. Read the [English usage card](https://huggingface.co/datasets/JooYoon/riidolaya-statehint-v4-preparation/blob/5f741b7e0e5a59358da83e4ab2850a9a9083a2bb/docs/preview005/README.en.md).
All previous 001–004 assets and tags remain fixed. Releases are cumulative: do not concatenate them.

Train ancestry is frozen across 937 original, held and reserve designs. Separate
heldout cases are being checked against that ledger. Authoring, design review and
exact-prose review with labels hidden initially are separate roles; AI role separation
does not establish statistical independence or human truth.

The full 1,200-family/2,400-row study still needs 360 validation/calibration/test
families and 720 wordings. New V4 fitting, prediction and operational mutations
remain zero. Four fixed learning conditions and the 0.9/0.05 display gates are
unchanged. See the [review record](https://github.com/teamswyg/laya-tools/issues/155#issuecomment-6020154513).
The sections below retain historical snapshots.

## Historical preparation preview004 — 2026-10-07

The train-only corpus now contains **593 fictional scenarios, 1,186 bilingual rows and 537 declared lineages**.
Of 684 original candidates, 91 remain held for semantic, scope, technical-coherence or novelty concerns.
AI reviewers read exact texts model-blind with expected labels visible; anchoring and synthetic-author bias remain.

[HF preview004](https://huggingface.co/datasets/JooYoon/riidolaya-statehint-v4-preparation/tree/6fd2cd9a0e13890e758978837469d7ec4efb8cbe) is published:
all 29 files / 3,268,472 bytes were downloaded and matched against original bytes and SHA-256.
The fixed tag resolves to that commit. Read the [English usage card](https://huggingface.co/datasets/JooYoon/riidolaya-statehint-v4-preparation/blob/6fd2cd9a0e13890e758978837469d7ec4efb8cbe/docs/preview004/README.en.md).
All prior assets and tags remain unchanged. Releases are cumulative snapshots; do not concatenate them.

Three pre-fit reinterpretations retained selected-range review closure, input-readiness closure and explicit stop-now purpose.
Original text, labels, disagreements and full field changes remain preserved; relabeling created no new scenarios.
Author self-reconsideration is not a second independent vote. See the [review record](https://github.com/teamswyg/laya-tools/issues/155#issuecomment-6019329113).

The full 1,200/2,400 corpus and 840/120/120/120 partitions remain incomplete: 247 more train families and
360 separately prepared validation/calibration/test families are needed. New V4 fitting/forwards,
heldout authoring and operational changes remain zero. Sections below preserve historical snapshots.

## Latest preparation preview003 — 2026-10-06

The reviewed train-only subset now contains **450 fictional scenarios, 900 bilingual rows and 420 declared lineages**. Of492 authored candidates/984rows,42families/84rows remain held for semantic, scope, technical-coherence or novelty concerns. AI reviewers read exact texts with expected labels visible; anchoring and correlated judgement remain. This is not human gold or product accuracy.

[HF preview003](https://huggingface.co/datasets/JooYoon/riidolaya-statehint-v4-preparation/tree/ea40b5a46ffd9342b18927a4be04e3a18be8a02f) is published: all23files/1887186bytes were downloaded and compared against original bytes and SHA-256. Tag v4-preparation-003 resolves to that commit. Read the [English usage card](https://huggingface.co/datasets/JooYoon/riidolaya-statehint-v4-preparation/blob/ea40b5a46ffd9342b18927a4be04e3a18be8a02f/docs/preview003/README.en.md). Prior001/002assets and tags remain fixed; do not concatenate these cumulative snapshots.

All192texts in the latest batch were reviewed and90scenarios retained. Six direct same-scope contradictions were included as unclear, while six scenarios remain held, including one describing explicitly different operations. Related functional contract contrasts remain grouped conservatively. See the [latest review](https://github.com/teamswyg/laya-tools/issues/155#issuecomment-6018368161).

Complete1200/2400data, grouped840/120/120/120partitions and execution locks remain pending. New V4 fitting/forwards, heldout authoring and operational changes remain0. Existing models and.9/.05gates stay fixed while original authoring continues in parallel. The002/001sections below preserve historical snapshots.

## Latest preparation preview002 — 2026-10-06

The reviewed train-only subset now contains **275 fictional scenarios,550 bilingual rows and269 declared lineages**. Of300 original candidates/600rows,25families/50rows remain held for semantic, technical-coherence or repeated-template concerns. An AI reviewer read every exact text with expected labels visible; anchoring and correlated AI judgement remain. This is not human gold or product accuracy.

[HF preview002](https://huggingface.co/datasets/JooYoon/riidolaya-statehint-v4-preparation/tree/1b8f4a45b0d132ba328126e12333eb1f8725a055) is published: all17files/855062bytes were downloaded and matched against original bytes and SHA-256. Tag v4-preparation-002 resolves to that commit. Read the [English usage card](https://huggingface.co/datasets/JooYoon/riidolaya-statehint-v4-preparation/blob/1b8f4a45b0d132ba328126e12333eb1f8725a055/docs/preview002/README.en.md). Preview001 assets and tag remain fixed; the two previews are cumulative snapshots and must not be concatenated.

All four [PR165](https://github.com/teamswyg/laya-tools/pull/165) CI gates passed and the bot merged the source-identical tree. The real Go structure checker also passed on550rows. Complete1200-family/2400-row data, splits and execution locks remain pending. New V4 fitting/forwards, heldout authoring and operational effects remain0. See the [latest checks](https://github.com/teamswyg/laya-tools/issues/155#issuecomment-6017588135).

The numbers and CI-pending statements below preserve the earlier preview001 snapshot.

The goal is inexpensive assistance for **progress, completion reports and questions** in development prose using a tiny Go model. A completion report is an author's claim, not verification that a task is done. This work prepares judgments for labels or emoji; it creates no display and writes no task state at this stage. Product cost savings and quality gains remain unverified.

The comparison parent is the previously trained Go v0.2 model, **32,960 bytes (about32KiB)**. The new fitting driver also uses Go cross-entropy and AdamW. It needs no Python or GPU and is separate from Laya neural-network, LoRA and ternary-weight training. Existing models and display gates are not automatically replaced.

The current data covers newly authored fictional development scenarios, **all in the training partition**.

| Data status | Scenario families | Korean/English rows |
| --- | ---: | ---: |
| All authored originals | 108 | 216 |
| Retained after AI review | 95 | 190 |
| Quarantined for disagreement, scope or scenario similarity | 13 | 26 |
| Full proposal | 1,200 | 2,400 |

Originals and disagreements are retained. Names or filler changes do not create new scenarios. The current subset is class-unbalanced, and **the full1200-family/2400-row corpus is unfinished**. This is AI-authored and AI-reviewed material, not a human-verified golden set or independent product observations. New V4 fits:0; authored heldout rows:0; state writes:0.

People and agents use the same Go command. First check the structure of one supplied training file.

```sh
riidolaya corpus-check --partition train --rubric-sha256 "$RUBRIC_RECEIPT_SHA256" < train.jsonl
```

It checks bilingual pairs, duplicate IDs, declared lineages and input bounds, returning counts only. A pass does not establish semantic truth, translation correctness or training rights. Explicitly supplying a final-test file does read it; this command does not enforce the fitting driver's final-test seal. See the [structure-check guide](https://github.com/teamswyg/laya-tools/blob/c0d8b16e7270c2592a55f5b9ee1225e531b271f9/internal/statehintcorpus/README.en.md).

A **complete ready-to-run plan is still pending**: it must pin the full originals, splits, reviews, source and executable. The following maintainer check is for when that plan exists; the example paths do not refer to files already created.

```sh
go build -trimpath -o .cache/statehint/v4-fit ./cmd/riido-statehint-tune-v4
.cache/statehint/v4-fit --plan .cache/statehint/v4/PLAN.ready.json --check
```

Use Go1.27.1 and a verified clean source commit. `--check` reads the parent and train/validation/calibration files, with no model forwards, fitting or final-test text access. Actual fitting is a separate explicit `--fit` procedure. The fixed proposal compares three parent warm starts with one fresh start, emphasizing wrong completion proposals in validation. The .9/.05 display gate stays fixed. Separate calibration and a saved lock must precede final-test access. The [driver guide and limits](https://github.com/teamswyg/laya-tools/blob/c6d83093deb4c0d2fea8d667452c38877243d7ca/internal/statehintfit/README.en.md) currently point to source under review.

At this draft's snapshot, [PR164](https://github.com/teamswyg/laya-tools/pull/164) passed CI and merged at [`c0d8b16`](https://github.com/teamswyg/laya-tools/commit/c0d8b16e7270c2592a55f5b9ee1225e531b271f9); its merged tree was checked against the reviewed tree. [PR165](https://github.com/teamswyg/laya-tools/pull/165), containing the new fitting driver, is awaiting CI. Code checks are separate from a new fitting run or product-quality evidence. Dataset publication is handled separately and the verified preview link is recorded below.

This page adds V4 preparation status while preserving existing Wiki context. Earlier measurements, failures and status-at-the-time are not rewritten. The [V3 record](https://github.com/teamswyg/laya-tools/wiki/State-Hints-V3-EN) and [chronological research history](https://github.com/teamswyg/laya-tools/wiki/Research-History-75) remain available.

[한국어](State-Hint-V4-Preparation-KO)

The public preparation dataset [preview001](https://huggingface.co/datasets/JooYoon/riidolaya-statehint-v4-preparation/tree/9afc5f509938094b4f258fcc77eb0f664a2dee3a) contains 190 train rows. All 11 files / 233373 bytes were reread at the pinned commit; all 10 explicit assets matched their original bytes and SHA-256. Tag v4-preparation-001 resolves to that same commit. This is not a model or a completed 2400-row training result.
