# V4 preparation: development progress, completion-report and question hints

<!-- statehint-wiki-current-start -->
## Where are we now?

**The web preview is running; at ③ we have written all 400 new sources and are completing observation records and independent meaning review.** The prior whole-data failure at 400 scenarios, 1,200 bilingual families and 2,400 messages and the separate definition pilot’s **FAIL** remain preserved. The later source-coverage attempt also records **L1 FAIL**: five of 48 observations were held, and the review-start timestamp was missing. Semantic quality and usefulness in actual use remain unproved.

### Progress map at a glance

```mermaid
---
config:
  flowchart:
    wrappingWidth: 300
    rankSpacing: 42
    nodeSpacing: 24
---
flowchart TB
    A["DONE · ①②<br/>Design · Edit messages"]
    B["CURRENT · ③<br/>Validate data"]
    C["PLANNED · ④⑤<br/>Compare models · Test in use"]
    A --> B --> C
    classDef done fill:#ecfdf5,stroke:#047857,color:#064e3b,stroke-width:2px,font-size:24px;
    classDef current fill:#fff4cc,stroke:#8a6500,color:#332600,stroke-width:4px,font-size:26px;
    classDef later fill:#f1f5f9,stroke:#64748b,color:#0f172a,stroke-width:2px,stroke-dasharray:4 3,font-size:24px;
    class A done;
    class B current;
    class C later;
```

Read from top to bottom. **The thick-bordered ③ Validate data** is our current position; old failures remain preserved while collection and review of a new whole cohort continue.

- **Done:** ① Design → ② Edit messages
- **Current:** ③ Validate data · Collect new sources · Record observations
- **Planned:** ④ Compare models → ⑤ Test in use

### What can I try now?

Follow the [local web instructions](https://github.com/teamswyg/laya-tools/blob/main/docs/live-claims-demo.en.md). Whenever you edit a message, the real small Go model independently displays ❓ response-request, 🛠️ progress-report and ✅ completion-report hints. The model file is 73,988 bytes; this demo needs neither a GPU nor an external inference API. It is our own Go classifier, not converted Laya weights.

Percentages are internal model scores, not an accuracy guarantee. The highest-scoring candidate and final decision are displayed separately; insufficient scores produce **abstention**. Inputs are processed by the local server without storage. The local address is **http://127.0.0.1:8877**; actual browser edits and result updates were verified, and client behavior tests passed **10/10**. Abstentions were also observed for question and completion examples. [PR181](https://github.com/teamswyg/laya-tools/pull/181), [PR182](https://github.com/teamswyg/laya-tools/pull/182) and [PR185](https://github.com/teamswyg/laya-tools/pull/185) merged after CI passed.

**An executable web feature and adequate semantic quality require separate evidence.** Actual Riido label/state writes remain zero.

A separate diagnostic locked 24 new messages and executed each once. [PR186](https://github.com/teamswyg/laya-tools/pull/186) merged after CI passed at [98aedc8](https://github.com/teamswyg/laya-tools/commit/98aedc8). Its **72 outputs were 2 present, 21 absent and 49 abstentions**, retaining an incorrect accepted positive current-work result for an explicitly negated English work report (model score 0.946170). Publication and remote byte verification of the [immutable HF follow-up documents](https://huggingface.co/JooYoon/riidolaya-development-claim-hints-semantic-contrast-v0.1/tree/9b1b72df18c8c8c24e8e6e464c733ec3a7a3a5ab) are complete. This small AI-authored diagnostic is not accuracy or human gold. Diagnostic, demo and position-probe inputs and variants remain excluded from future training, evaluation and model selection.

### New definition pilot: what did we learn?

Preserving the prior full-data failure, we checked the rubric on a separate original set of 48 scenarios and 96 bilingual comments excluded from training.

| Check | Result | Interpretation |
| --- | --- | --- |
| Both panels' reference records | **384 records · 1,152 head judgments** | Complete and locked; zero missing, blocked or technically failed records |
| First-panel rater agreement | Preregistered agreement gates passed | Evidence that AI raters read similarly; not model accuracy |
| First-panel state support | **11/36 conditions failed · nine with zero support** | Every shortfall concerns semantic UNKNOWN |
| First-panel UNKNOWN support | Korean request 1/2 · progress 0/0 · completion 1/0; all three English heads 0/0 | Each number is one rater's count among 48 comments |
| Rubric revisions | **Zero** | No qualifying clause defect; the planned second panel used the exact same rubric |
| Final reconciliation | **Complete · FAIL** | Structural, record, review and agreement conditions were met; the first 11 UNKNOWN-support failures remain |

**Semantic UNKNOWN and model abstention differ.** UNKNOWN means the text itself does not support a definite semantic judgment; abstention means the model scores do not meet configured thresholds. The second panel cannot erase the first failure. This failed admitted pilot does not authorize final-source authoring or training.

### Later source collection: where did it stop?

The separate attempt to broaden source observations retained **48 attempts, 43 acceptances and five holds**. Three holds concerned the scope of multiple negative propositions, one unsupported negation and one event/utterance-time confusion. **The review-start UTC record was also missing, so L1 remains FAIL**. This attempt created **zero comments, head judgments or Fits**. The 43 accepted observations do not establish a full-collection pass.

The source-observation schema added two missing values—multiple distinct negative propositions and explicit event-reference time—at **exactly four enum nodes**. Independent **SOURCE peer review found zero P1/P2 items**; adoption is limited to **a separate prospective procedure**. Existing failures and held records were not relabeled, and the amendment alone does not admit formal collection or training.

### Preparation tools and the next step

| Item | Current evidence | What it establishes |
| --- | --- | --- |
| [Position-feature experiment PR187](https://github.com/teamswyg/laya-tools/pull/187) | Linux, macOS, secrets and quality passed in [CI 37721102012](https://github.com/teamswyg/laya-tools/actions/runs/37721102012); bot-merged at 2026-10-08 03:28:26 UTC as [28647fa](https://github.com/teamswyg/laya-tools/commit/28647fa9dc5b998f18b8436a933f1e901019cb17) | Distinguished **six** controlled, authored pairs whose original features matched. Development feature time was about **2.08×**, workspace **30,744→54,312 bytes**. No semantic accuracy improvement or model promotion is established; it is not integrated with the current model |
| [Receipt-before-read tool PR188](https://github.com/teamswyg/laya-tools/pull/188) | Full local race/vet, format, public replay and secret scans passed. Linux, macOS, secrets and quality all passed in [live CI 37723143888](https://github.com/teamswyg/laya-tools/actions/runs/37723143888); bot-merged at 2026-10-08 03:51:00 UTC as [2dce3e7](https://github.com/teamswyg/laya-tools/commit/2dce3e7b6e9fbca6745ccfa18a8c8c275c56ebdc). Source-tree equivalence verified | Saves a start record before this tool opens bounded input, then a result record after verification and before output. It does not prove an agent’s earliest read, global start, review quality or S2 authority |

The small public procedure created eight original units totaling 2,419 bytes once; a blind coder read each once and verified the pins. Structure and SOURCE checks passed 8/8, mandatory completeness 7/8, and the intended missing control was rejected. However, projected coded records, lock and receipts exceeded the operator's **32,768-byte persistence-stage cap**, so it **STOPPED** before saving. The original procedure has no coded lock or PASS. Later preservation and separate development examination are not its resumption. Procedure fixtures and variants remain permanently excluded from formal data, training and model selection.

### What Go transfer and development examination established

The follow-up Go transfer verified a saved key, recovered eight original units and created **eight development-review bundles**. A separate examiner actually read all eight, verified every source/observation byte-count and hash binding, and found no separate unresolved source-meaning defect. Examination nevertheless stopped on one shared metadata defect: **the prior stop record was actually 2,504 bytes, but its reference declared zero**. This does not establish changed file content; the producer exported Go's unset value instead of the verified size.

Go V2 now exports the verified read's size and hash. Omitted/null/zero/actual-size tests and the actual 2,504-byte metadata regression passed. An actual test exporting the verified size/hash reference to a new file also recorded exit code 0. Unknown size is null; zero with a nonempty-content hash is rejected. **The verified metadata export and independent narrow concern closure are complete.** Original bundles, examination results and STOPs remain unchanged. Neither the repair nor development review establishes an original procedure PASS, formal-data qualification or model quality. [Public results](https://github.com/teamswyg/laya-tools/issues/155#issuecomment-6053728964)

### Storage savings and execution costs are separate

The SoA storage experiment reduced representation size by **approximately 28.9%**, but decoding was **approximately 1.35× slower with 2.25× allocated bytes**. It was therefore not integrated into the current decoding path. This small development measurement does not establish total-memory/GPU-memory savings or faster inference.

### Current work: collect and review a new whole cohort

Verified at **2026-10-08T18:00:57.124Z**: source authoring, observations and evidence **400/400**; independent meaning review with verified completion records **255/400**. Currently verified unresolved semantic-record holds: **ten**. The original reviewers independently accepted six bounded corrections at 156, 162, 176, 184, 192 and 198 after checking the complete records against their prior independent observations. Changes were confined to five official and 21 support pointers; original-source rereads, original-record overwrites and model changes were zero. All original holds, procedural failures and auxiliary IO limitations remain.

Two disjoint actual reviewer ranges, **256–265 and 266–275, now run in parallel**. Neither range is presumed complete. Each reviewer reads each original once and saves independent observations before seeing the coder's meanings. A separate bounded read-only assessment is starting for the ten verified holds. AI role separation is not human gold or provider independence.

[Full-acceptance/graph bridge PR194](https://github.com/teamswyg/laya-tools/pull/194) passed independent recheck and full local race, vet, format and redacted secret checks. A counterexample using the same actor under different role IDs was fixed. At verification, Linux and secrets CI passed; **macOS CI remains running**, with automatic merge pending. Success covers generic structural declarations only. Actual historical adapters, meaning, rights and whole-data qualification remain necessary.

New families, comments, head references and Fits remain **zero**. Whole-source qualification precedes **1,200 bilingual families / 2,400 comments**; full reference/support/style/safety qualification precedes **exactly two equally budgeted fixed-parent siblings**. Frozen 280/40/40/40 splits, DEV30 short/10 general and .9/.05/T1 stay unchanged. The current research web preview remains available; production quality and usefulness remain unproved, with zero actual Riido writes or model promotion.

[Progress issue](https://github.com/teamswyg/laya-tools/issues/155)

**Update at 2026-10-08T18:16:09.939Z:** [PR194](https://github.com/teamswyg/laya-tools/pull/194) passed Linux, macOS, secrets and quality CI and auto-merged at **2026-10-08 18:08:11 UTC** as [9522bc0](https://github.com/teamswyg/laya-tools/commit/9522bc0824dfcaf1aa675b2a6b8824e0f42c09c8). All 13 merged public files match their reviewed byte/hash pins.

Independent review verified by completion records: **280/400**, with **13 unresolved semantic-record holds in that verified scope**. The six correction acceptances and all old holds/errors remain. Two later actual ranges and separate bounded hold analysis continue in parallel. New families, comments, head references and Fits remain **zero**. Actual historical adapters and whole-source qualification precede 1,200 bilingual families / 2,400 comments; whole-data qualification precedes the two matched sibling Fits. Production quality and practical usefulness of the current web model remain unproved.

<details>
<summary>Prior whole 2,400-input QA results and preserved records</summary>

### Current counts

| Item | Current result | Next check |
| --- | --- | --- |
| Frozen whole | **400 scenarios · 1,200 bilingual families · 2,400 messages** | Retain the full scope, originals, one editorial pass and one revision |
| Korean and English first references | **1,200 / 1,200 each complete · locked** | Diagnose differences without changing first labels |
| Separate bilingual meaning references | **1,200 pairs · 9,600 review axes complete · locked** | AI review accepted 1,149 pairs and **held 51**; this is not human accuracy or a gold set |
| Full data QA | **FAIL · three blockers** | 51 fresh-frame holds · 158 unresolved nonstyle concerns · 7 support cells below minimum |
| DEV support | **11 of 18 cells pass · 7 fail** | At least 20 distinct families and 10 groups per cell; one cell fails the group minimum |
| New training in this preparation | **0 runs · not ready for training** | Diagnose causes and review the next separate study design |

**Frozen inputs and completed reference review do not establish training-data acceptance.** Full scope was retained; model creation, new Fits, model serialization and actual application writes remain **0**. Human accuracy and operational usefulness remain unproven.

### Current work

1. **Retain the current failure.** The pinned Go QA tools checked the whole scope once. The comparer recorded exit code 2 and `BLOCKED_BEFORE_ALL_FITS`. We remain at data validation.
2. **Diagnose the causes.** Review source and creation-trace evidence, and definitions that separate absent assertions from unclear context in bilingual judgments. Do not decide which rater is wrong or relabel first outputs.
3. **Prepare the next separate study.** Source/provenance, bilingual context definitions and relevant primary research are under review. No new protocol is selected. There is no budget reset, further wording edit, easier subset or lowered gate.

### What are we building?

We are preparing a small Go model that offers **❓ response-request · 🛠️ progress-report · ✅ completion-report** hints for Riido development comments. Hints describe a comment's meaning; they do not verify factual task completion. The default remains **OFF**, with no actual application writes.

<details>
<summary>Source diagnostics, reference differences and retained review history</summary>

**Retained review history:** all 1,395 entries remain: 1,218 style diagnostics + 19 individual substantive resolutions + 158 unresolved nonstyle concerns. Style diagnostics do not resolve meaning or source concerns. The separate 51 fresh-frame holds also remain.

**Conditional source concerns:** the 120 `SourceLineage` concerns are not proven leakage events. Current diagnostics identify 42 explicitly incomplete per-frame source mappings and 78 partial creation traces with no specified authenticated criterion. Known source occurrence, factual ancestry and independence are not established. The frozen conditional map conservatively groups possible coupling into 374 components: 365 single-group components and 9 multigroup components containing 35 groups in total, with at most 10 groups in one component. This precautionary map is not proof of factual source ancestry or independence.

**Bilingual first-reference differences:** 317 of 1,200 pairs disagree across three judgment heads (107 · 178 · 214 by head). These are not model-accuracy figures. Of 499 differing head comparisons, 477 are Korean `False` → English `Unknown`; the main diagnosis concerns absent-versus-unclear assertion/context distinctions. These counts do not adjudicate which rater is wrong or authorize relabeling.

**Difference and hold overlap:** 9 pairs have both disagreement and a hold; 308 disagreement only; 42 hold only; 841 neither. Of 21 fidelity holds, 3 disagree and 18 agree. Reference agreement alone does not establish a meaning-validation pass.

</details>

<details>
<summary>Validation criteria, study changes and retained failures</summary>

**Whole inputs and first records:** 400 scenarios × three related expression frames × Korean and English = 2,400 messages. Originals, one editorial pass, one revision, Korean/English first references and the separate first bilingual review remain locked and retained. The earlier 120-message authoring pilot is excluded.

**Original v4 length study:** initial misses 640 → 578 after the one allowed edit. The original length gate remains **FAIL**. The 87 compact / 306 general / 7 uncertain priorities are not actual length judgments. The original long-message criterion remains ten SAME meaning-accepted general-family pairs with BOTH messages at least 65 Unicode codepoints.

**Separate B2 successor study:** this correlated study followed length knowledge using the same full scope. Length quotas are observed diagnostics, and style remains a diagnostic only. Original failures do not become passes, and this is not an independent replication. Meaning, source, naturalness, input bounds, support, precision and operational usefulness remain hard gates. The input limit is **4,096 UTF-8 bytes**, not characters or codepoints. This full data QA failure is also retained; there is no Fit readiness.

**Earlier source-only checks:** typed payload sizes are 73,784 + 30,744 = 104,528 bytes (about 102 KiB). These are not heap or RSS measurements. Zero allocation in 11 cases and a race-check pass cover the Go arrays, exclusive buffer and own nonsemantic extractor only; actual model-performance benchmarks remain 0. This is not a current ML benchmark or proof of inference performance.

</details>

[Current full-QA record](https://github.com/teamswyg/laya-tools/issues/155#issuecomment-6046180651) · [HF preparation snapshot · before whole QA](https://huggingface.co/datasets/JooYoon/riidolaya-development-short-core-pilot-v0.1/tree/eedbc2175a92298652b77a11e16c026b5ecb2b6b/followups/full2400-first-reference-preparation-v0.1) · [한국어](State-Hint-V4-Preparation-KO)

The HF link is an immutable preparation snapshot from before whole QA. At that draft stage, all 1,200 first references in each locale were locked, while separate bilingual review covered 780 / 1,200 pairs with 420 remaining. Bilingual review is now complete, and subsequent whole QA recorded **FAIL**; the table above shows the current status. This is not a raw-data or new-model release.

</details>
<!-- statehint-wiki-current-end -->
<details>
<summary>Detailed verification of the 120 scenario designs</summary>

### Recently verified

- Go checked references and correction records for 120 scenarios / 360 bilingual concept families. Actual training messages: 0.
- The 71 pending hypotheses, including scaffold links, form four candidate review components; the largest contains 117 scenarios. These are not confirmed lineages or independent sample counts.
- A prospective plan reviews 300 compact and 100 general candidates before wording and allocation. Actual assignments: 0; all existing criteria remain unchanged.

[80-concept design and audit](https://github.com/teamswyg/laya-tools/issues/155#issuecomment-6036325132) · [Preservation-verified HF followup](https://huggingface.co/datasets/JooYoon/riidolaya-development-short-core-pilot-v0.1/tree/d0f754c20a539555e434047f7341e6ff5c2b1a53/followups/recruitment80-v0.1)

- The third 40-group tranche resolves six scope/attribution/link findings with one retained 26-field correction; independent semantic readback passed.
- Go prior-only reference and array-preservation bugs were fixed before actual input access. A closed format-mismatch attempt is preserved; the same pinned inputs then passed. No model/training qualification is claimed.

[120-concept join and repairs](https://github.com/teamswyg/laya-tools/issues/155#issuecomment-6037313901) · [Preservation-verified HF 120 followup](https://huggingface.co/datasets/JooYoon/riidolaya-development-short-core-pilot-v0.1/tree/7650033e5188ba1d50cd975aa01e58260bea7560/followups/recruitment120-v0.1)

</details>


<details>
<summary>Details of the earlier 120-message authoring pilot</summary>

<!-- statehint-detail-snapshot-start -->
## Current: 120-row short-core authoring pilot failed; full recruitment design underway

All 120 inputs/60 bilingual families/20 groups, separate-locale first votes and frame verdicts are sealed. The Go join validates pins, structure, ordering, all 360 evidence records and zero normalized duplicates. **The fixed protocol fails at 56/60 accepted frames**: 1 assertion and 3 naturalness holds. All inputs, holds and disagreements remain; no result-driven rewrites occurred.

Designated≤16/17–32-codepoint coverage is KO 18/18, 17/18 and EN 15/18, 18/18. Both general groups meet the same accepted pair with both locales ≥65 rule. Eleven style-flagged and four frame-held families do not overlap, affecting 15/60 families. Locale label agreement and AI frame QA are neither model accuracy nor human gold. Unknown counts are KO R1/A2/C2 and EN R2/A0/C0.

**The 120 rows are excluded from training, model evaluation, gold and final 2400 counts.** The full target remains 400 groups / 1,200 bilingual families / 2,400 rows, with DEV 20-family/10-group support per locale, attribute and state, original style and 0.9/0.05/T1 gates. The first provisional 40-group / 120-family concept tranche is complete with preliminary AI metadata QA; the remaining 360 groups and full registry review are unfinished. all 400 concepts, lineage, bilingual brevity, bands and splits require review/freeze before new wording.

The next proposed procedure allows one label-blind input editorial pass and at most one retained revision, then a single all 2,400 input seal, fresh locale first votes and separate frame/QA. Editing is planned as AI review, not native-human validation. Human criteria and operational usefulness still need separate evidence. New Fits 0, total 23, model queries/application writes 0; qualification unproven. Source/publicCI remain at #179.

Only verified owned reproducible Go build caches released 274.23 MiB. Original data, votes, models, profiles and proofs remain; owned cache is now about 227 MiB. This is disk cleanup, not inference-memory measurement.

[Issue result](https://github.com/teamswyg/laya-tools/issues/155#issuecomment-6035417753) · [Verified bilingual HF aggregates](https://huggingface.co/datasets/JooYoon/riidolaya-development-short-core-pilot-v0.1/tree/fe811bb65df6b501742de7304152dae758755014). All 6 files / 28,269 bytes, full bytes/SHA and tag `short-core-pilot-v0.1` verified. No raw rows, per-item votes or models published.
<!-- statehint-detail-snapshot-end -->

</details>

<details>
<summary>Expand earlier research history</summary>


---

<!-- statehint-wiki-natural-short2400-failure-history-start -->
## Natural-short comments: Phase A preparation failed

The A0 corpus is not admitted for training. Both versions are complete: 2,400 Korean/English rows, 1,200 families and 400 registered groups; 2,400 role-separated blind first votes and 1,200 whole-family frame audits are sealed. TRAIN has 1,680 rows; DEV/CAL/TEST each have 240. Initial votes/audits are preserved and held families stay in all primary denominators.

Author–AI reviewer head disagreements are TRAIN 60/5,040 and protected 14/2,160. Overall agreement is 7,126/7,200=98.97%; KO 3,566/3,600=99.06%; EN 3,560/3,600=98.89%. All three labels agree across a language pair in author 1,198/1,200=99.83% and reviewer 1,184/1,200=98.67% families. AI workflow correlation can hide shared errors. These are not model accuracy, human gold or meaning preservation; role separation and 400 registered groups do not prove full independence.

| Held families | TRAIN | DEV | CAL | TEST | Total |
|---|---:|---:|---:|---:|---:|
| Meaning frame | 236 | 7 | 12 | 15 | 270 |
| Style | 85 | 96 | 79 | 68 | 328 |
| Frame or style, deduplicated | 299 | 99 | 84 | 78 | 560 |

Frozen failures: TRAIN ≤16 code points KO 167/168 and EN 126/168; EN 17–32 241/252. All six DEV language×head unknown cells fall below 20 families for each reference source; the full-cohort 10-group minimum passes. English short DEV has ≤16 1/30 families and 17–32 20/30. Source-pin, structure and UTF-8 evidence checks pass, without proving semantic correctness. Label equality cannot release frame/style holds, and clear subsets cannot replace full denominators. No label error or impossibility of short English is inferred.

The next short-first approach is a conceptual proposal only: recruit minimal identifiable development-task situations before wording, bin and hash assignment, preserving general context, negation, ambiguity and quoted scope. Require a fresh whole-group version and prospective blind QA. New authoring/replacements have not started; minimums and labels are unforced.

New Fits 0; existing research total 23; qualification false; application writes 0. Models/profiles and protected raw-root barriers remain. Public source has the existing PR #179 tree; no new source/CI result is claimed. Copied-source checks on owned fake fixtures are private structural verification.

The HF failure diagnostic is published and verified in `JooYoon/riidolaya-development-natural-short-preparation-v0.1`; tag `natural-short-preparation-v0.1`; revision `7d27ff32c4fdc00e102a265b993ea3d67c6ccd9d`. The result below records complete remote byte/SHA and tag verification.

[Verified immutable HF diagnostic](https://huggingface.co/datasets/JooYoon/riidolaya-development-natural-short-preparation-v0.1/tree/7d27ff32c4fdc00e102a265b993ea3d67c6ccd9d) · [Issue result](https://github.com/teamswyg/laya-tools/issues/155#issuecomment-6034757767). All six files (43,809 bytes), full bytes/SHA and resolved tag were verified. No raw rows, per-item votes or models were published.
<!-- statehint-wiki-natural-short2400-failure-history-end -->

---

<!-- statehint-wiki-history-training-audit23-start -->
[![CI](https://github.com/teamswyg/laya-tools/actions/workflows/ci.yml/badge.svg)](https://github.com/teamswyg/laya-tools/actions/runs/37587560067) [![HF audit](https://img.shields.io/badge/Hugging%20Face-training%20audit-yellow)](https://huggingface.co/datasets/JooYoon/riidolaya-development-training-audit-v0.1/tree/e5d84eb3747d8163dd4369c909962db94ceb36f0)

## Prior progress: inspect references before another Fit — 2026-10-07

We research tiny Go hints for response/activity/completion reports in development comments. **23 actual research Fits; 0 new Fits this stage; no operationally qualified model.** The preceding MLP failed its frozen conditions, with completion precision 24/32, and was not promoted.

The Go audit inspected all 1,680 public training rows. Per locale, activity unknown is 57/840(6.8%) and completion unknown 66/840(7.9%). No text has at most 16 Unicode code points; 17–32 counts are 24 Korean / 0 English. Bytes, code points, tokens and semantic complexity differ. Operational priors and causes of model failure remain unproven.

A frozen hash order selected 40 whole groups / 240 rows without labels or model outputs. A fresh AI role sealed all original-target-blinded first judgments before comparison: 716/720 head agreement (99.44%),236/240 exact three-head row agreement (98.33%). **This measures AI reference consistency, not model accuracy or human gold.** Four discrepancies and both vote sets remain unchanged. Zero exact normalized duplicates do not prove semantic independence.

[PR179](https://github.com/teamswyg/laya-tools/pull/179) passed full Linux/macOS CI and public-data reproduction, then bot-merged with the same tree. All 8 owned [HF aggregate files (40,854 bytes)](https://huggingface.co/datasets/JooYoon/riidolaya-development-training-audit-v0.1/tree/e5d84eb3747d8163dd4369c909962db94ceb36f0), full bytes/SHA and resolved release tag were verified. [Usage and aggregates](https://github.com/teamswyg/laya-tools/tree/45c01ab5ddf04902cd85fb03fc6751071d14fd12/experiments/state-hints-training-audit) · [Verification record](https://github.com/teamswyg/laya-tools/issues/155#issuecomment-6033544151).

```sh
bash scripts/verify-claims-training-audit.sh
```

The script downloads our immutable public corpus and compares Go output with the frozen record. It performs no model inference, training or app writes. One whole audit observed 0.61s wall/0.04s user CPU/13,205,504B peak RSS. Raw profiles, real-work text/IDs and per-item references stay private.

The [marking criteria](https://github.com/teamswyg/laya-tools/blob/45c01ab5ddf04902cd85fb03fc6751071d14fd12/experiments/state-hints-claims/PRODUCT-MARKING.en.md) treats ❓/🛠️/✅ as candidate request/activity/completion-report marks. Subtask completion is not whole-task completion. Attribution, scope, reply context and event version belong to the adapter; current models accept text only. Helpful marks still need human evidence.

A new 2,400-row data-preparation plan was frozen before wording: group split 1,680/240/240/240train/dev/cal/test, fresh dev 180 short-focused plus 60 general rows. The later proposal is one matched WarmFit per sibling from the same parent, old versus new training, with no general-comment CE regression. New wording and future Fits have not started. Preserve exposed-evaluation non-reuse, calibration/test seals, existing .9/.05 precision/support rules, default OFF and zero app writes. Prior experiments and failures remain below as history.
<!-- statehint-wiki-history-training-audit23-end -->

---

<!-- statehint-wiki-history-mlp23-start -->
[![CI](https://github.com/teamswyg/laya-tools/actions/workflows/ci.yml/badge.svg)](https://github.com/teamswyg/laya-tools/actions/runs/37581357569) [![HF research](https://img.shields.io/badge/Hugging%20Face-MLP16%20v0.1-yellow)](https://huggingface.co/JooYoon/riidolaya-development-claim-hints-mlp16-v0.1/tree/31705b576851edba30f10c0e26fd22793ffc6f56)

## Prior research: MLP16 failed to improve semantic quality — 2026-10-07

We aim to provide inexpensive hints about **question, progress and completion-report claims** in development comments for humans and agents. A completion report is not proof of completed work. Production defaults remain OFF, application writes remain zero, and no model is operationally qualified.

Cumulative actual research Fits are **23**. We fitted fresh linear and 16-hidden-unit MLP arms once each, using the same unchanged 1,680 original synthetic training rows and 2,048 contextual features. Sample order, 40 epochs, batch 32, AdamW, seed 1729 and 2,120 updates were fixed for both. Separate roles authored, blindly reviewed and adjudicated 360 bilingual evaluation rows, 180 paired families and 60 declared related groups. Both fitted models were saved before evaluation was read. The 240 contrast and 120 general-comment rows are **AI references, not human gold**.

| Fresh AI-reference evaluation | Cold linear | Cold MLP16 |
| --- | ---: | ---: |
| Mean three-head CE, lower is better | 0.895682 | 1.086637 |
| Korean unknown-target CE | 2.001345 | 2.871491 |
| English unknown-target CE | 2.133387 | 2.617800 |
| Korean completion correct/proposed | No proposals; precision undefined | 9/11 |
| English completion correct/proposed | No proposals; precision undefined | 15/21 |
| Pooled completion correct/proposed | No proposals; precision undefined | 24/32 = 75% |

Mean CE delta, MLP minus linear, was **+0.190955**, with a declared-group paired-bootstrap 95% interval of **[+0.125168, +0.258100]**. General-comment CE worsened by 0.051024. Request/activity/completion gated-true false positives rose from zero to 1/2/2 in Korean and 1/2/6 in English. **Every frozen research-progress condition failed:** better mean CE, lower unknown CE in both languages, no per-head false-positive increase, and no general-stratum regression. Zero linear completion proposals establish neither 0% precision nor 100% safety. The prior continuation model's CE of 0.878159 is descriptive only: its 4,240-update history is not an equal-budget control.

The whole command took **2.22 seconds** in a single run, with peak process RSS **18,169,856B** and Go heap at reporting **7,385,360B**. Go 1.27.1 required no GPU/MPS. MLP artifact/model structure/caller workspace sizes are **131,972/131,776/31,000B**. File size, static structures, Go heap and whole-process memory are distinct. Single warm observations over the same 16 original synthetic inputs and 20,000 calls measured MLP **6.923µs** and linear **7.265µs** per call. They establish no statistical speedup or application SLA. Both process allocation counters increased by 16B/one allocation; that cannot be attributed to Predict.

[PR178](https://github.com/teamswyg/laya-tools/pull/178) passed all CI gates and bot-merged with the reviewed source tree. Model bodies remain on the [immutable HF research version](https://huggingface.co/JooYoon/riidolaya-development-claim-hints-mlp16-v0.1/tree/31705b576851edba30f10c0e26fd22793ffc6f56), not GitHub. [Usage](https://huggingface.co/JooYoon/riidolaya-development-claim-hints-mlp16-v0.1/blob/31705b576851edba30f10c0e26fd22793ffc6f56/README.en.md) · [aggregate results](https://huggingface.co/JooYoon/riidolaya-development-claim-hints-mlp16-v0.1/blob/31705b576851edba30f10c0e26fd22793ffc6f56/study.aggregate.json) · [protocol and verification record](https://github.com/teamswyg/laya-tools/issues/155#issuecomment-6032760499).

Humans and agents can explicitly select the model with `riidolaya claims --model ./claims.rcm --jsonl` to inspect research JSONL output. Hints do not automatically change application labels, emoji or task states. Existing models and policies are not automatically replaced.

Protocol deviations remain recorded. Root opened an interrupted 240-row partial-review file to count lines, so we do not claim zero pre-fit file IO. Text and labels were neither displayed nor parsed; a fresh independent full 360-row review did not reuse partial votes. Initial admission failed on ID syntax with zero actual Fits. A compatibility mapping then changed identifiers only and preserved every other byte.

Repeated synthetic scaffolds and correlated AI judgement remain; declared groups are not proven semantically or statistically independent. This original float Go classifier is not a pretrained Laya fine-tune or a BitNet/1.58-bit LLM. Shout-out to [laya.tools](https://laya.tools/) for prior low-cost semantic tools. Human gold, product usefulness and cost savings remain unproven.

Next PDCA clarifies human/product marking criteria and independent references, then audits annotations, class distributions and missing context using training material only. A separate next hypothesis and fresh evaluation must be frozen before further Fits. This exposed evaluation will not become training, selection or per-case tuning material: no grid, third Fit or automatic quantization on it. Existing .9/.05, precision/support rules and calibration/final-test seals persist. Public assets contain own synthetic training, own weights and aggregates only, with no real-work text, private IDs, per-row scores or raw profiles. Prior parent/ternary models, failures and the historical records below remain preserved.

All 11 owned HF files (1,747,361 bytes), immutable revision, resolved tag and exact Go output on original public examples were verified. Publication verification is separate from operational qualification.
<!-- statehint-wiki-history-mlp23-end -->

---

<!-- statehint-wiki-history-through-21-start -->
[![CI](https://github.com/teamswyg/laya-tools/actions/workflows/ci.yml/badge.svg)](https://github.com/teamswyg/laya-tools/actions/runs/37575092999) [![HF research](https://img.shields.io/badge/Hugging%20Face-semantic%20contrast%20v0.1-yellow)](https://huggingface.co/JooYoon/riidolaya-development-claim-hints-semantic-contrast-v0.1/tree/a94997978f4cd4a7dfbf2cbd4c0c22dee143d7ba)

## Historical research at21 Fits: semantic-quality improvement — 2026-10-07

A tiny Go classifier assists with **development progress, completion-report and question hints**. Completion is a claim about identifiable development work, not proof that real work is complete. Ordinary program/runtime state alone is distinct from a work report. Application writes remain zero and production defaults remain OFF.

There are **21 actual research Fits**. This study ran one fixed 40-epoch continuation, adding 2,120 updates from the original float parent, and compared it with the previously frozen equal-update float control. It retained 1,440 original synthetic training rows and substituted 240 new original contrasts. Independent roles authored, blindly reviewed and adjudicated 360 fresh evaluation rows; their body remained sealed until the candidate Fit completed.

| Fresh AI-reference evaluation | Fixed control | Candidate |
| --- | ---: | ---: |
| Mean three-head CE, lower is better | 0.996490 | 0.860646 |
| Korean unknown-target CE | 2.832803 | 2.279912 |
| English unknown-target CE | 2.769224 | 2.111350 |
| Gated-true false positives | 2 | 2 |
| Korean completion correct/proposed | 19/20 | 13/14 |
| English completion correct/proposed | 5/6 | 5/6 |

The predeclared research-progress conditions passed. CE delta was −0.135844, with a 95% paired lineage-bootstrap interval of [−0.154294, −0.117779]. **General-stratum CE worsened by 0.023867.** Candidate pooled completion precision of 18/20, 90%, still fails operational requirements; English completion coverage is 5/55, about 9.09%. Both models still abstained on all six head decisions in two private snapshot comments. Human gold, product usefulness and cost savings remain unproven.

This is a 73,988-byte float RSC artifact, not ternary, LoRA or converted pretrained Laya weights. The whole fit/evaluation/save/bootstrap command took 1.07 seconds with about 14.39 MiB peak RSS. Single warm runs on 16 fixed original inputs measured 6.58µs for the candidate and 6.18µs for the control. Both retain 73,784-byte model storage and a separate 30,744-byte caller workspace. These observations establish no speedup or application SLA.

[PR177](https://github.com/teamswyg/laya-tools/pull/177) passed every CI gate and bot-merged with the reviewed tree. All 13 files, 1,622,281 bytes, of the [immutable HF release](https://huggingface.co/JooYoon/riidolaya-development-claim-hints-semantic-contrast-v0.1/tree/a94997978f4cd4a7dfbf2cbd4c0c22dee143d7ba), tag `semantic-contrast-v0.1`, were read back with exact bytes/SHA, tag resolution and Go example output parity. Parent/control/ternary assets and failure history remain preserved.

Humans and agents can explicitly use Go1.27.1 and `riidolaya claims --model model/claims.rsc --jsonl`. [Usage](https://huggingface.co/JooYoon/riidolaya-development-claim-hints-semantic-contrast-v0.1/blob/a94997978f4cd4a7dfbf2cbd4c0c22dee143d7ba/README.md) · [aggregates](https://huggingface.co/JooYoon/riidolaya-development-claim-hints-semantic-contrast-v0.1/blob/a94997978f4cd4a7dfbf2cbd4c0c22dee143d7ba/RESULTS.development.json) · [verified record](https://github.com/teamswyg/laya-tools/issues/155#issuecomment-6031853003).

Fixed .9/.05, precision/support requirements and original/existing calibration/test seals persist. The newly exposed 360-row evaluation cannot become later training, selection or per-case tuning material. Only original synthetic fit data, own weights and aggregates are public; no real-work text, private IDs, per-row scores or raw profiles. This is research progress, not operational qualification.


[![CI](https://github.com/teamswyg/laya-tools/actions/workflows/ci.yml/badge.svg)](https://github.com/teamswyg/laya-tools/actions/runs/37570232457) [![HF research](https://img.shields.io/badge/Hugging%20Face-ternary%20v0.1-yellow)](https://huggingface.co/JooYoon/riidolaya-development-claim-hints-ternary-v0.1/tree/66c9a81222bd9895b6976de464abcb67c0c8ebcb)

## Previous ternary research record — 2026-10-07

The target is inexpensive **development progress, completion-report and question hints**. Completion is a textual claim, not proof that real work is complete. No application state is written and production defaults remain OFF. This experiment uses the project's Go classifier trained on original synthetic data; pretrained Laya encoder comparisons remain separate history.

One matched float continuation and one QAT continuation bring the prior 18 research Fits to **20**. PTQ adds zero Fits. Float artifacts are 73,988B versus ternary 4,023B; per-model storage is 73,784B versus 3,880B. Count the separate 1,215B shared decoder and 30,744B caller workspace. Whole-process peak RSS was about 10.0–10.7MiB, distinct from a roughly 19-fold model-storage reduction.

Single before/after runs over 16 fixed original synthetic inputs, 20,000 iterations, measured QAT at 17.70→7.21µs and PTQ at 17.64→7.12µs; original float took 7.19µs in the latter round. Fixed artifacts and exact output checksums stayed unchanged, with no extra refit. This shows decoder improvement, not superior speed to float, GPU/MPS acceleration or an application latency guarantee.

**No operationally qualified model.** Exposed 240-row diagnostic mean CE was original float 0.416372, matched float 0.352619, PTQ 0.558685 and QAT 0.428378. QAT underperforms matched float; Korean completion has zero proposals and English completion4/4 lacks minimum support. All four models abstained on all six head decisions in two private comment observations. Abstention is not semantic correctness or demonstrated usefulness.

[PR176](https://github.com/teamswyg/laya-tools/pull/176) passed every CI gate and bot-merged with the reviewed tree. The [immutable HF version](https://huggingface.co/JooYoon/riidolaya-development-claim-hints-ternary-v0.1/tree/66c9a81222bd9895b6976de464abcb67c0c8ebcb), tag `ternary-claims-v0.1`, has14owned files/150,732B, all read back with exact bytes/SHA and Go example output parity. The standard Hub .gitattributes was inspected separately. Parent assets, failures, .9/.05 gates and old/new calibration/test seals persist. Weights are only on HF; no real-work text, per-row scores or raw profiles are public.

After optional download, use Go1.27.1 and `riidolaya claims --model model/qat.rqt --jsonl`. Humans and agents receive unqualified research JSON; CPU inference requires no Python/GPU or remote model call. [Model usage](https://huggingface.co/JooYoon/riidolaya-development-claim-hints-ternary-v0.1/blob/66c9a81222bd9895b6976de464abcb67c0c8ebcb/README.md) · [public aggregates/scopes](https://github.com/teamswyg/laya-tools/blob/9846f1b63972cccacb605a7a1982939f5f75b2b2/experiments/state-hints-claims-ternary/RESULTS.development.json) · [verified record](https://github.com/teamswyg/laya-tools/issues/155#issuecomment-6031062084).

The next semantic experiment is separate from compression. Its [Plan was fixed before wording/model outputs](https://github.com/teamswyg/laya-tools/issues/155#issuecomment-6030919673); independent roles prepare240training and360fresh evaluation rows. Training and26wording repairs passed label-hidden AI review, evaluation review is underway, and new Fits remain0. Independent human gold and real product usefulness remain unproven.

The following historical figures belong to their original targets and splits. The current three-claim development-work corpus is managed separately from the older eight-intent corpus.


## Previous research history — 2026-10-07

The target is inexpensive **progress, completion-report and question hints** for development comments. A completion report is a textual claim, not verified work. **Production defaults remain OFF and all actual application writes remain 0.** No learned candidate has passed the prospective quality gates or entered current calibration/final-test selection or promotion.

The full original **1,200-family/2,400-row** corpus is complete: 840 train and 120 each validation/calibration/test, 840 declared connected groups. Originals, holds, votes and group-only corrections remain preserved. Disclose the first 41 ID-cue risk, later 319 opaque IDs, selecting-role authorship of 13 non-test cases and correlated AI history. These are not human gold or 2,400 independent product observations. Current calibration/final test remain sealed.

| Actual learned Go study | Observation and limit |
|---|---|
| Four fixed V4 arms | 155–165/240 validation correct; all insufficient support |
| Two feature arms | 176/240 Simple, 179/240 Contextual; English completion 1/0, unqualified |
| Two completion-supervision arms |Augmentation 183/240 diagnostic; internal completion precision .96 fails |
| Two capacity arms |MLP 322/354 internal; 35/37 completion precision fails; English diagnostic support 1 |
| Two smoothing arms |Internal C 14/14; diagnostic completion proposals 0 and undefined precision |
| Four domain arms |Linear 171→181,MLP 178→185/240 diagnostic; English completion support≤1, all unqualified |
| One supervised shared Laya-feature Go head |118/354 internal, 92/240 diagnostic; gated proposals 0 in both, precision undefined |

**Seven learned Go studies / 17 actual fit arms** retain confidence .9 / margin .05 and all support/precision/cost requirements. Earlier internal research choices do not override prospective quality failures. The shared probe uses original AI-reviewed labels, not teacher pseudo-labels or human gold; it performs no backbone fit. Source [PR171](https://github.com/teamswyg/laya-tools/pull/171), [PR172](https://github.com/teamswyg/laya-tools/pull/172) and [PR173](https://github.com/teamswyg/laya-tools/pull/173) all passed CI and were bot-merged. Code CI is separate from model qualification. Read the [latest safe aggregate record](https://github.com/teamswyg/laya-tools/issues/155#issuecomment-6029182397).

The published [shared probe](https://huggingface.co/JooYoon/riidolaya-statehint-laya-shared-probe-v0.1-development/tree/9bf5aa8de6d238883a2704a95d27a68709b60878), tag `laya-shared-probe-v0.1`, contains a 4,320-byte RSP feature head. Its Go cached-feature fit/evaluation phase took 1.72 s with peak RSS 24,182,784 bytes. Fresh prose still requires the large frozen Laya encoder; extraction made 1,680 MPS calls, with whole-command 128.79 s and peak RSS 2,976,038,912 bytes. Small head size/Go-phase RSS do not establish low-memory novel-text inference or a serving SLA.

The separate [frozen Laya reference report dataset](https://huggingface.co/datasets/JooYoon/riidolaya-statehint-laya-reference-v0.1-development/tree/d39d47f14c54e9b2a13f1ffde8cb50c3a6029551), tag `laya-reference-v0.1`, preserves 240 actual MPS calls: whole-command 24.24 s, peak RSS 2,887,172,096 bytes. Base 89/240 and published delta 88/240 had no Korean gated proposals; no qualified teacher was established and formal eligibility was unassessed. Historical temperatures/instructions differ. These resource scopes are not a matched speed/memory comparison; sampled MPS allocation overlaps RSS and is not an additive transient peak.

Earlier immutable research releases remain available: [dev-comment domain](https://huggingface.co/JooYoon/riidolaya-statehint-dev-comment-domain-v0.1-development/tree/3089e05d2066ec61c548e7b205573f9e9c372369), [features](https://huggingface.co/JooYoon/riidolaya-statehint-feature-ablation-v0.1-development/tree/8b67ad8b8cec1e82d66a077163cf45642f0b7217), [completion contrast](https://huggingface.co/JooYoon/riidolaya-statehint-completion-contrast-v0.1-development/tree/5c002f11f0f14faad9f6daaaf2873695c3b7ac30), [capacity](https://huggingface.co/JooYoon/riidolaya-statehint-capacity-v0.1-development/tree/74c58fec8aeb5e18709dff9e3f55f1d16f371bfd) and [smoothing](https://huggingface.co/JooYoon/riidolaya-statehint-label-smoothing-v0.1-development/tree/00be12b7dd90c8a6d26bcb587c5ea858b76d53f5). Follow their bilingual Go 1.27.1 examples and typed loaders; no model is automatically selected by the v1 CLI/SDK. The shared RSP loader consumes frozen feature vectors, not text. Models and report assets live on HF, not as binaries in Git.

### New authorized private live observation: two comments

The historical zero-comment snapshot did not mean zero body observations: 54 body observations already existed. A new authorized trial processed **two real comments** without training on private data. AI reference judgments were completed before the reviewer saw model outputs: neither comment contained an explicit question; one was a reminder with an unresolved response-request intent, and the other an attributed deployment/verification report with hedged completion. Neither verified task completion. The pinned parent v0.2 output `completion_report` at confidence 0.9091 for the reminder-like comment and `progress` at 0.5282 for the hedged report. Both primary-intent predictions disagreed with the AI reference. The unlearned literal/event assertion filter produced 0 candidates. There is no human gold, and a sample of 2 is not an accuracy/precision estimate or proof of filter safety.

| Timing/resource observation |Scope |
|---|---|
| Literal/event shadow internal 0.330042 ms |Two-comment processing observation |
| Shadow whole 0.01 s; peak RSS 5,898,240 bytes |Whole shadow command |
| Parent whole 0.41 s; peak RSS 12,517,376 bytes |Whole parent command, including startup |

These are one-run observations, not steady inference SLAs or a guaranteed speedup. [PR174](https://github.com/teamswyg/laya-tools/pull/174) passed Linux, macOS, secrets and quality checks and was automatically merged. It is a source-only unlearned assertion shadow, with no model, Fit or probabilities. It remains distinct from learned semantic hints. No labels, emoji, annotations or task states were actually written. Real names, texts, IDs, URLs, private paths and raw profiles are absent from this public record.

Most prior fits are standalone Go linear/MLP supervision; the shared probe trains a Go head on frozen Laya representations. No LoRA, ternary or backbone tuning is claimed. Shout-out to [laya.tools](https://laya.tools/); model licenses, provenance and limitations remain explicit. The previous preparation records below are unchanged.
### Next study: three development-work claims

[PR175](https://github.com/teamswyg/laya-tools/pull/175) adds the Go SDK, explicit `riidolaya claims` JSONL preview and fixed study runner. Response requests, current development work and completed work are separate true/false/unknown heads, with learned unknown distinguished from confidence abstention. The 73,988-byte RSC format is neither process memory nor 1.58-bit weights. Full local and GitHub CI checks passed; the exact tested tree was automatically merged.

Preserve 1,520 initial broad-code-domain annotations without fitting. One 840-row packet lacked response-unknown cases, and some annotations confused program events with work reports. The clarified target is **presence of development-work reports**. Runtime behavior and conflicting facts do not themselves establish completed work or unclear current-work claims.

New original data contain **1,200 bilingual families / 2,400 rows / 400 related story groups**, split before authoring into 280 training and 40 each validation, calibration and test groups. Three distinct comment situations in a story share its partition. Independent label-hidden AI review covered 840 training families / 1,680 rows and 120 validation families / 240 rows. Eleven training-row differences were adjudicated with originals preserved; validation had no differences. Calibration/final-test bodies remain sealed. AI references are not human gold; prior data, seals, models and gates are unchanged.

One actual fresh Fit made 2,120 updates over 40 epochs. Fit/evaluation/save/reload took 0.83s whole command with peak RSS 13,975,552 bytes (about 13.3MiB), a single observation rather than an inference SLA. Gated completion proposals were 0 Korean and 3/4 correct English: 75% completion precision and insufficient support failed screening. Unknown activity/completion references had only 3 families per locale, below the predeclared 5. All six attributes in two exposed private-comment diagnostics abstained on low confidence; abstention is not semantic success.

The [HF research model](https://huggingface.co/JooYoon/riidolaya-development-claim-hints-v0.1/tree/4a8c0efaa06f3873061c7a2aa4494964e6e2b7c1), tag `development-claims-v0.1`, was published with all 15 uploaded files byte/SHA-verified after redownload and SDK output parity. Standard Hub `.gitattributes` was reviewed separately. Only original training prose is packaged, with no evaluation/private prose or profiles. This is one separate-target Fit after the prior 17 studies, bringing actual Fits to 18; no operational qualification is claimed. See the [actual result and checklist](https://github.com/teamswyg/laya-tools/issues/155#issuecomment-6030081649).

<!-- statehint-wiki-history-through-21-end -->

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

</details>
