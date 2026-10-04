# 37개 개발 요청의 후보 순서 비교

다음 코호트의 입력 경로는 별도 [Go 사용 안내](https://github.com/teamswyg/laya-tools/blob/074c5c9a01ba48183930c20d1c1a187f75633caa/pkg/shortclaimdata/COHORT.ko.md)에 있습니다. 후보5/8개와 T/F/U·모호함을 보존하고, 완전히 알려진 요청만 기존 학습 변환기에 연결합니다. 감사 전용 연결의 불필요한4KiB 힙 할당을 없앴습니다. [초기/변경 후 근거](https://github.com/teamswyg/laya-tools/tree/074c5c9a01ba48183930c20d1c1a187f75633caa/experiments/short-claim/next60-cohort-reader)를 보세요. 새 코호트 관측·라벨·모델 학습은0이고 아래37개 결과는 바꾸지 않았습니다.

`riidolaya`의 작은 주장·힌트 모델은 검증할 후보의 순서를 제안하는 것이 목표입니다. 먼저 학습 없는 저렴한 방법을 기준으로 삼았습니다. **현재 어휘 순서 비교가 가장 좋은 기준이며, 새 모델이 이보다 유용하다는 증거는 아직 없습니다.**

| 학습 없는 방법 | 현재 순서의 첫 후보가 정답 | 첫 정답까지 단위 검사 수 | 순열의 요청별 평균 검사 수 |
| --- | ---: | ---: | ---: |
| 입력 순서 유지 | 6/37 | 71 | 1.9595 |
| BM25 | 26/37 | 51 | 1.3784 |
| 어휘 순서 비교 | 29/37 | 48 | 1.3378 |
| 제한된 규칙 | 26/37 | 51 | 1.3784 |

표는 보존한 Mac 실행의 결과입니다. Linux BM25·제한된 규칙의 순열 평균은 동점 반올림 영향으로1.3649였습니다. 양쪽 모두 어휘 순서 비교가 가장 좋았으며, 환경 차이를 성능 향상으로 계산하지 않습니다.

둘째 후보만 고르면 현재 자료에서 28/37입니다. 정답 위치가 `[6,28,3]`으로 치우쳐 있으므로 현재 순서의 적중률만 보고 학습 효과라고 말하면 안 됩니다. 제한된 규칙은 이 자료의 문장을 지원하지 않아 247회 모두 BM25로 되돌아갔습니다. 독립적인 규칙 성능이 아닙니다.

37개 요청의 기본 순서와 전체 순열210개를 각각 비교했습니다. 실제 호출247회, 순위988개, 활성 점수2,928개입니다. **독립 표본은247개가 아닙니다.** 2후보 요청과3후보 요청의 순열 수가 다르므로 요청별 평균을 동일하게 가중했습니다. 동점에서는 현재 표시 순서를 유지하고 후보를 제거하지 않습니다. 요청마다 유리한 방법을 골라 기준으로 삼지도 않습니다.

검사당 비용1을 가정한 진단입니다. 어휘 비교의 요청별 합계49.5와 완벽한 순서의 하한37 사이에는 약25.25%의 가상 여지가 있습니다. 완벽한 모델을 얻었다는 뜻이 아닙니다. 실제 검증기·전처리·추론·되돌아가기 비용을 모두 재야 전체 작업량5% 개선을 주장할 수 있습니다. 시간·토큰·금액·CPU/GPU 개선은 이 실험에서 측정하지 않았습니다.

실행 결과는 [results.json](https://github.com/teamswyg/laya-tools/blob/fcf64766d176c1b493baebcb2ca64b8a58fcb7b0/experiments/short-claim/next60-development37-bias-audit/results.json), 실행 후 파일 대조는 [POSTCLOSE](https://github.com/teamswyg/laya-tools/blob/fcf64766d176c1b493baebcb2ca64b8a58fcb7b0/experiments/short-claim/next60-development37-bias-audit/POSTCLOSE.actual.public.v1.json), 별도 Node 구현의 전체 행렬 재계산은 [INDEPENDENT-READBACK](https://github.com/teamswyg/laya-tools/blob/fcf64766d176c1b493baebcb2ca64b8a58fcb7b0/experiments/short-claim/next60-development37-bias-audit/INDEPENDENT-READBACK.actual.public.v2.json)에 있습니다. 별도 구현은 저장된 점수를 이용한 순서·순열·집계 검증입니다. BM25 점수 산출 자체나 실제 검증 비용을 독립 측정한 것은 아닙니다. 기존 조건별 미상 값은 원래 근거에 보존하며 부정 정답으로 바꾸지 않습니다.

Node 재계산이 확인한 집계와 확인하지 않은 JSON 필드는 [범위 보충](https://github.com/teamswyg/laya-tools/blob/fcf64766d176c1b493baebcb2ca64b8a58fcb7b0/experiments/short-claim/next60-development37-bias-audit/READBACK-SCOPE.ko.md)에 명시합니다.

Go1.27.1이 있는 저장소에서 재현하세요.

```sh
bash scripts/verify-next60-bias37.sh
```

이 명령은 자체 대조 사례를 검사하고, 공개37행을 읽어 학습 없는 비교를 한 번 실행합니다. 새 출력만 생성하며 원본 라이브러리·모델·Fit은 실행하지 않습니다. Linux/macOS 점수의 절대·상대 오차 기준은 각각1e-12입니다. 각 환경에서 저장한 실제 점수로 전체 순열의 순위·동점·비용·행렬 해시를 다시 계산해 정확히 대조합니다. 데이터·라벨·분모·학습 없음 등의 공통 사실은 동일해야 합니다. 오차 허용으로 실제 점수나 순위를 바꾸지 않습니다.

첫 Linux CI는 Mac 결과와 모든 집계까지 같아야 한다는 검사에서 실패했습니다. [Linux 실제 결과](https://github.com/teamswyg/laya-tools/blob/fcf64766d176c1b493baebcb2ca64b8a58fcb7b0/experiments/short-claim/next60-development37-bias-audit/LINUX-AMD64.actual.public.v1.json)의 최대 점수 차이는 약5.33e-15였지만, 한 요청의 BM25 두 점수가 같은 값이 되어 순열별 검사 횟수가 달라졌습니다. [독립 재계산](https://github.com/teamswyg/laya-tools/blob/fcf64766d176c1b493baebcb2ca64b8a58fcb7b0/experiments/short-claim/next60-development37-bias-audit/LINUX-INDEPENDENT-READBACK.actual.public.v1.json)은 Linux 자체 행렬과 집계가 정확함을 확인했습니다. [차이 기록](https://github.com/teamswyg/laya-tools/blob/fcf64766d176c1b493baebcb2ca64b8a58fcb7b0/experiments/short-claim/next60-development37-bias-audit/PLATFORM-READBACK.actual.public.v1.json)에 실패와 양쪽 결과를 보존합니다. 이 차이는 모델 성능 향상이나 실제 작업량 감소의 증거가 아닙니다. 점수가 충분히 떨어진 후보 쌍의 순서 일치는 계속 검사하고, 매우 가까운 점수의 순서 변화는 별도로 보고합니다.

결과 파일이 너무 크면 성공을 반환하지 않습니다. 저장이 정상적으로 끝난 경우에 한해 실패 원인·실행 횟수를 작은 기록에 보존합니다. 쓰기·동기화 실패는 별도 오류입니다. 이 유지보수 소스는 기본 CLI나 Codex에 자동 등록되지 않습니다.

다음은 [별도20→60 수집 계획](https://github.com/teamswyg/laya-tools/blob/fcf64766d176c1b493baebcb2ca64b8a58fcb7b0/experiments/short-claim/next60-development37-bias-audit/NEXT-COHORT.ko.md)입니다. 기존37행·새 수집 집단·보호된 도메인별2,400개 평가를 구분합니다. 이번 새 학습·독립 그룹·모델 활성화는0입니다.

[English](Bias37-EN) · [HF37 게시 기록](https://github.com/teamswyg/laya-tools/blob/fcf64766d176c1b493baebcb2ca64b8a58fcb7b0/experiments/short-claim/next60-hf37-publication/README.ko.md)

HF37 게시 검증과 후속 Linux/macOS·보안·quality CI가 모두 통과했습니다. PR133은 자동 병합됐고, 검사한 코드와 병합 코드의 전체 Git 트리가 동일합니다. 첫 비교 CI의 실패와 양쪽 결과는 보존했습니다.

[PR #133](https://github.com/teamswyg/laya-tools/pull/133) · [새 CI / Fresh CI](https://github.com/teamswyg/laya-tools/actions/runs/37156465890).

다음 수집의 [xxhash 단일 부모 감사](https://github.com/teamswyg/laya-tools/blob/07dcdf45794227ae264d98ea5a2456ccb11e8902/experiments/short-claim/next-cohort-xxhash-audit/README.ko.md)를 실행했습니다.75회 관측은 독립 사례75개가 아닙니다. 같은 입력에서도 해시값 비교는7/15, 전체 상태 비교는15/15를 만족했습니다. 계보가 미확인인 이 부모는 학습에서 제외하며 기존37행을 유지합니다. 로컬 재현과 저장 자료 대조는 통과했고 [PR135](https://github.com/teamswyg/laya-tools/pull/135)은 Linux/macOS·secrets·quality CI를 통과해 봇이 병합했습니다.

실제 힌트 시험에서는 기존 비활성 모델이7/15 후보 legacy를1위로 추천했고 BM25·어휘 비교는15/15 direct를 골랐습니다. [사후 반례 설명](https://github.com/teamswyg/laya-tools/blob/134b76aec31814ee0d8368ffdc90fbe1486674d8/experiments/short-claim/next-cohort-xxhash-audit/posthoc-hint-preview/README.ko.md)에 전체 점수와 선택적 재실행을 보존했습니다. 한 사례이며 기본 활성화/새 학습은 없습니다. [PR136](https://github.com/teamswyg/laya-tools/pull/136)은 Linux/macOS·secrets·quality CI를 통과해 봇이 병합했습니다.
