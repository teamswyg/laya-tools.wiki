# laya-tools · User Guide / 사용자 안내

[xxhash 다음 부모의 실제 감사](https://github.com/teamswyg/laya-tools/blob/07dcdf45794227ae264d98ea5a2456ccb11e8902/experiments/short-claim/next-cohort-xxhash-audit/README.ko.md) · [Actual next-parent xxhash audit](https://github.com/teamswyg/laya-tools/blob/07dcdf45794227ae264d98ea5a2456ccb11e8902/experiments/short-claim/next-cohort-xxhash-audit/README.en.md): 입력15개×후보5개에서 direct/reconstruct15/15, legacy/digest7/15, roundtrip10/15였습니다. 실제587 API 호출과 전체75회 관측을 고정하고, 전체 JSON102,643B를4,219B gzip으로 저장·해제·재실행 대조했습니다. 부모1개이며 계보 미확인으로 학습 제외입니다. [PR135](https://github.com/teamswyg/laya-tools/pull/135)은 Linux/macOS·secrets·quality CI를 통과해 봇이 병합했습니다. / One parent,75 finite trials and587 actual API calls. Full observations are losslessly stored and reproduced; lineage remains unresolved and this is not training/model benefit. PR135 passed Linux/macOS, secrets and quality CI and was merged by the CI bot.

[미확인·모호함 보존 입력](https://github.com/teamswyg/laya-tools/blob/074c5c9a01ba48183930c20d1c1a187f75633caa/pkg/shortclaimdata/COHORT.ko.md) · [Unknown-preserving input](https://github.com/teamswyg/laya-tools/blob/074c5c9a01ba48183930c20d1c1a187f75633caa/pkg/shortclaimdata/COHORT.en.md): 5/8후보에서 U를 false로 바꾸지 않고, 모호한 요청의 T/F 사실도 보존합니다. 감사 전용 Go 연결은 측정된 힙 할당0 B·0회입니다. 전체 메모리·모델 절감 수치는 아닙니다. [PR134](https://github.com/teamswyg/laya-tools/pull/134)는 Linux·macOS·secrets·quality 통과 후 CI 봇이 동일 트리로 병합했습니다. / U never becomes negative and ambiguity retains known T/F facts. The audit-only bridge measured0 B/0 heap allocations; this does not measure total memory or model savings. PR134 passed Linux/macOS/secrets/quality and the CI bot merged the identical tree.

[학습 없는37개 후보 순서 비교](Bias37-KO) · [Nonlearned37 ordering comparison](Bias37-EN): 어휘 비교29/37, 둘째 후보 고정28/37. 가상 비용 진단이며 모델·전체 작업 개선은 미입증입니다. / Lexical top1=29/37 versus always-second28/37. Unit-cost diagnostic; no demonstrated model or whole-work gain.

[실제39행 관측·37행 개발 자료](Native-Wire3-KO) · [Actual39 observations and37 development rows](Native-Wire3-EN): 실제 원본 메서드96회, 최대 RSS 약11.63MiB, 고정 조건819개 독립 비교 일치. 통과24·불일치12·미확인3행이며 두 요청의 라벨6개를 추가해 개발37행을 생성했습니다. 원천 독립성·보호 평가·새 Fit 추가는0입니다. CI132 통과·동일 트리 병합 후 HF37 게시와 읽기 검증을 마쳤습니다. /96 directly observed original methods, child maximum RSS about11.63MiB, and819 matching independent predicate comparisons.24T/12F/3U support six labels for two requests, yielding37 local development rows. New source independence, protected evaluation and Fit remain0. CI132 passed/merged the identical tree, and HF37 publication/readback completed.

**필요한 기능부터 선택해 사용하세요. / Start with the feature you need.**

[결과 파일·외부 검증 연결 검사](https://github.com/teamswyg/laya-tools/blob/ff391d5630c272258a8223a8f00d6e5b894ae9b8/experiments/short-claim/next60-durable-evidence/README.ko.md) · [Result file and outside verification pipeline](https://github.com/teamswyg/laya-tools/blob/ff391d5630c272258a8223a8f00d6e5b894ae9b8/experiments/short-claim/next60-durable-evidence/README.en.md): 고정 배열 기반 준비 코드와 실제 임시 파일/저널의 Sync·응답 연결을 93개 테스트·152개 하위 사례로 확인했습니다. API는 가짜이며 새로운 원본·모델 실행이나 학습 자료 추가는 0입니다. 잘못된 최대 파일의 Go 할당량은 약 91.9% 줄었고 정상 파일의 속도 개선은 입증하지 못했습니다. PR131은 CI를 통과해 병합되었습니다. / Fixed-array preparation and actual temporary-file/journal Sync/ACK passed 93 controls and 152 subcases. APIs remain owned fakes; new original/model runs and training additions are zero. Allocated bytes fell about 91.9% for a malformed maximum file, with no established valid-file speed gain. PR131 passed CI and merged.

[검증 기록을 작게 저장하는 Go 준비 코드](https://github.com/teamswyg/laya-tools/blob/82ee3148de0bc1a7b3716e51c2397789150bed30/experiments/short-claim/next60-compact-evidence-preparation/README.md) · [Compact Go evidence preparation](https://github.com/teamswyg/laya-tools/blob/82ee3148de0bc1a7b3716e51c2397789150bed30/experiments/short-claim/next60-compact-evidence-preparation/README.en.md): 확인되지 않은 값은 그대로 남기면서 검증 결과 저장을 줄이는 작업입니다. 공개 합성 검사 34개와 저장소 전체 race 검사를 통과했습니다. 한 행의 직렬화 실험은 중앙값 12.958µs→1.133µs, 할당량 5,888→586B/op였지만 할당 횟수는 3→7로 늘었습니다. 실제 원본 실행·모델 추론·전체 작업 비용 개선은 아직 검증하지 않았습니다. / This work reduces stored evidence while preserving unknown values. All 34 public synthetic controls and the full repository race checks passed locally. A matched one-row serialization microbenchmark measured median 12.958µs→1.133µs and 5,888→586B/op, with allocation count increasing from 3 to 7. Original execution, model inference and whole-work savings remain unverified. [변경과 CI / Change and CI](https://github.com/teamswyg/laya-tools/pull/130).

[로컬37행 후속 자료](Development37-KO) · [Local37-row successor](Development37-EN): 기존35 prefix 보존, Reader37 전체 값 일치; HF37 고정 게시·62파일 읽기 대조·37행 Viewer 검증 완료입니다. /35-row prefix preserved,37 complete Reader matches; HF37 fixed publication,62-file readback and37-row viewer checks complete.

[이전35개 개발 자료 게시 기록](Next60-Development-KO) · [Earlier35-request publication record](Next60-Development-EN): 요청 35·라벨 102, 새·변경 84파일과 표 35행 전체 값 일치, 새 학습 0회. / 35 requests, 102 labels; 84 new/changed files and all 35 viewer rows matched; zero new Fits.

[개발용 학습 자료 2개 확정](Native2-Training-KO) · [Two qualified development-training requests](Native2-Training-EN): 후보 정답 5개·기존 입력 제한 통과, 새 학습 0회 / Five candidate labels, existing input limits passed, zero new fits.

[첫 두 과제의 실제 동작 확인](Native2-Observation-KO) · [Actual checks for the first two requests](Native2-Observation-EN): 기존 초안의 요청 2개·입력 9개·관측 23개를 실제 Go 원본으로 확인했습니다. 자식 최대 RSS 약 9.11MiB·전체 시간 약 0.37초입니다. 관측 당시 적격은 0개이며 후속 결과는 위의 학습 자료 안내를 보세요. / Two existing draft requests, nine inputs and 23 observations were checked against original Go behavior. Child maximum RSS was about 9.11MiB and whole-child time about 0.37s. Qualification was zero at observation; subsequent admission is linked above.

[코드 동작에서 학습 정답 만들기](Claim-Behavior-Validation-KO) · [Turning behavior into training labels](Claim-Behavior-Validation-EN): 요청3개 추가 후 같은 조건으로 실제 학습했지만 확인31회로 단순 정렬27회를 넘겨 실패했습니다. 새 모델은 비활성입니다. / Adding3 verified requests under the same recipe yielded31 checks versus the lexical control's27; utility failed and the model remains inactive.

[공개 함수 동작 검증과 학습 자료 확장](Source-Behavior-80-KO) · [Public behavior verification and training data](Source-Behavior-80-EN): 사전 기대값24개 일치, 새 학습 정답0 /24 matching fixed expectations, zero new training labels.

[다음 학습 자료를 만드는 과정](Claim-Data-Preparation-KO) · [Preparing the next training data](Claim-Data-Preparation-EN): 함수 예제와 사용자 요청, 후보의 실제 동작과 설명·학습 적격성을 구분합니다. / Separate function fixtures from user requests, and candidate behavior from caption fidelity and training eligibility.

| 사용 목적 / Goal | 한국어 | English |
|---|---|---|
| 모델 없이 코드 검색·실행 계획 시작 / Start without a model | [처음 시작하기](Getting-Started-KO) | [Getting started](Getting-Started-EN) |
| 설치·검색·라우팅·저장소 선택·에이전트 인터페이스 / Commands and interfaces | [전체 사용법](https://github.com/teamswyg/laya-tools/blob/main/README.md) | [Full usage](https://github.com/teamswyg/laya-tools/blob/main/README.en.md) |
| 모든 후보를 남기는 작은 동작 힌트 / Small hints that retain every candidate | [모델 없는 Go 도구](https://github.com/teamswyg/laya-tools/blob/main/experiments/short-claim/USAGE-56.ko.md) | [Model-free Go tool](https://github.com/teamswyg/laya-tools/blob/main/experiments/short-claim/USAGE-56.en.md) |
| 라이선스·공개 범위 / Licensing and publication scope | [라이선스 안내](Licensing-and-Project-KO) | [Licensing guide](Licensing-and-Project-EN) |

Codex 연동은 선택 사항입니다. 현재 도구의 추천은 실험이며 실제 사용량·비용 절감을 입증하지 않았습니다. / Codex integration is optional. Recommendations are experimental; actual usage or cost savings have not been established.

작은 주장 모델 연구에서는 확인 순서를 제안하고 독립 검증을 남기는 방식을 시험합니다. 새 데이터 추가 모델과 기존 두 모델은 효용 검사를 실패해 비활성입니다. / Tiny claim research proposes a verification order while retaining independent checks. The new data-addition model and the two earlier models failed utility gates and remain inactive.

- [최근 실제 비교76](Claim-Diagnostic-76-KO) · [Latest actual diagnostic76](Claim-Diagnostic-76-EN)
- [선택형 Go 압축 가중치: 저장 공간과 CPU 비용](Packed-Weights-78-KO) · [Optional packed Go weights: storage and CPU tradeoff](Packed-Weights-78-EN)
- [자료의 동작·설명을 구분하기](Source-Observation-73-KO) · [Separating source behavior and descriptions](Source-Observation-73-EN)
- [저장 형식과 메모리의 차이](Compact-Storage-73-KO) · [Storage size versus memory](Compact-Storage-73-EN)
- [Go 계산 개선: 같은 점수·할당량, 두 예제 약20~24% 시간 감소](https://github.com/teamswyg/laya-tools/tree/main/experiments/short-claim/feature-prefix-74) · [Identical-score Go optimization](https://github.com/teamswyg/laya-tools/blob/main/experiments/short-claim/feature-prefix-74/README.en.md)

이전 안내의 측정값·실패·당시 진행 상태는 원문 그대로 보존했습니다. / Earlier measurements, failures and status-at-the-time remain verbatim:

- [시점별 연구 안내 원문 / Previous chronological guide](Research-History-75)
- [기존 전체 연구 링크 / Previous full research index](Research-Index-75)
- [전체 문서 목록 / Full documentation index](https://github.com/teamswyg/laya-tools/blob/main/docs/README.md)

[새37개 비교 CI / New37-comparison CI](https://github.com/teamswyg/laya-tools/pull/133): 첫 실패를 보존하고 점수 근접 동점·최초 종료 원인을 수정했습니다. 후속 로컬 검사와 [Linux/macOS·보안·quality CI](https://github.com/teamswyg/laya-tools/actions/runs/37156465890)가 통과했습니다. PR133은 봇이 자동 병합했고 검사·병합 트리가 같습니다. HF37 게시 검증은 완료했습니다. / Initial failures retained; near-tie platform comparison and first abort reporting corrected. Successor local controls and Linux/macOS/secrets/quality CI passed. Bot auto-merged PR133 with identical source/merge trees. HF37 publication verification is complete.

실제 힌트 시험에서는 기존 비활성 모델이7/15 후보 legacy를1위로 추천했고 BM25·어휘 비교는15/15 direct를 골랐습니다. [사후 반례 설명](https://github.com/teamswyg/laya-tools/blob/134b76aec31814ee0d8368ffdc90fbe1486674d8/experiments/short-claim/next-cohort-xxhash-audit/posthoc-hint-preview/README.ko.md)에 전체 점수와 선택적 재실행을 보존했습니다. 한 사례이며 기본 활성화/새 학습은 없습니다. [PR136](https://github.com/teamswyg/laya-tools/pull/136)은 Linux/macOS·secrets·quality CI를 통과해 봇이 병합했습니다. / An actual post-hoc hint preview ranked legacy (7/15) first with the inactive learned reference, while BM25/lexical ranked direct (15/15). [Complete counterexample and optional reproduction](https://github.com/teamswyg/laya-tools/blob/134b76aec31814ee0d8368ffdc90fbe1486674d8/experiments/short-claim/next-cohort-xxhash-audit/posthoc-hint-preview/README.en.md) are preserved. One parent, no training or activation; [PR136](https://github.com/teamswyg/laya-tools/pull/136) passed required Linux/macOS/security/quality CI and was merged by the CI bot.


[실제 packed 비용과 pprof](https://github.com/teamswyg/laya-tools/blob/702b31df8b0ceee760cfc77d00b100d9642440f2/experiments/short-claim/next-cohort-xxhash-audit/packed-real-preview/README.ko.md) · [Actual packed costs and pprof](https://github.com/teamswyg/laya-tools/blob/702b31df8b0ceee760cfc77d00b100d9642440f2/experiments/short-claim/next-cohort-xxhash-audit/packed-real-preview/README.en.md): 실제 공개 FP32 참조에서 모델 준비 Go 할당65,536B→41,024B를 관측했고, 전체 후보5개 Rank는 약130,616B→127,704B였습니다. 15개 점수 bit/후보 순서와 잘못된 추천은 그대로입니다. 별도 pprof sampled allocation에서 Features가 하위 호출 포함85.07%로 관측되어 다음 준비본 재사용 실험의 근거로 삼습니다. peak/RSS/GPU·SIMD 병목·모델 품질·Codex 절감을 확정하지 않습니다. 추가 CI 검사는 모델/raw profile 없는 저장 검증이며 실제 재실행은 선택적입니다. / The actual reference retained every score bit/order, including its failed recommendation. Encoded loading reduced interval Go allocation, while full-ranking allocation improved only slightly. Sampled profiling points to feature preparation; no whole-memory, SIMD, quality or LLM-savings claim. New saved CI reads no model/raw profile; actual replay is optional.

[PR137](https://github.com/teamswyg/laya-tools/pull/137) CI는 진행 중입니다. Linux·secrets 성공, macOS·quality 및 CI 봇 병합은 별도 확인합니다. / PR137 CI is in progress; do not infer full success or merge. [HF 추가 기록](https://huggingface.co/JooYoon/riidolaya-shortclaim-data-effect-failed-79/tree/6ed4e42ea3bbd0549752451e1320a434717d4c8c/followups/xxhash135-136-134b76a)은 기존 가중치·원래22파일을 유지한 공개 기록4개이며 새 학습이 아닙니다. / Four additive evidence files preserve all22 original files and weights, with no new training.
