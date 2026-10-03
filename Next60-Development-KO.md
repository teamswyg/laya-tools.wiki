# 작은 주장 모델을 위한 21개 개발 요청

지금 내려받을 수 있는 고정 배포본은 **요청 21개·후보 라벨 61개**입니다.
[Hugging Face `next60-21-finite-v1`](https://huggingface.co/datasets/JooYoon/riidolaya-shortclaim-next60-development/tree/next60-21-finite-v1)에 게시했고, Go reader로 21행의 문장·출처·라벨·가중치 대응도 확인했습니다. 새 모델 학습이나 이 추가 자료 검사의 모델 추론은 아직 0회입니다.

목표는 아주 작은 CPU·메모리 비용으로 여러 번 호출할 수 있는 **주장·힌트 모델**입니다. 요청에 도움이 될 후보를 좁히는 힌트를 주고, 최종 판단은 테스트와 검증 근거에 맡깁니다. 이번 배포는 그 학습 재료를 준비한 결과입니다. LLM 가속, GPU 효율이나 Codex 토큰 절감이 입증된 결과는 아닙니다.

| 단위 | 현재 고정 배포본 |
|---|---:|
| 서로 다른 의미 요청 | 21 |
| 후보 라벨 | 61: 긍정 21·부정 40 |
| 선택 후보 가중치 | 각각 1 |
| 고정 입력 변형 | 103 |
| 전체 원관측 | 305 |
| 선택한 학습 후보의 관측 | 301 |
| 재사용한 연결 그룹 | 76·77·78 |

입력 변형과 후보 실행 횟수는 독립 요청 수로 더하지 않습니다. 전부 `development_train` 자료이며 humanize 그룹 76, pflag/Cobra 그룹 77, mapstructure 그룹 78을 재사용합니다. 미관측 원천 가족이나 보호 평가 표본이 늘어난 것은 아닙니다. 라벨은 고정 입력에 대한 유한 근거이며 모든 입력에서의 동작을 보장하지 않습니다.

## 내려받아 읽기

HF에서 `development` 설정과 `train` split을 선택하세요. 실제 파일은
`releases/next60-21-finite-v1/next60-development-twentyone/data/train.jsonl`입니다. 루트의 옛 `data/train.jsonl`은 두 요청의 역사 자료이므로 현재 21행과 구분합니다.

다음은 현재 `hf` CLI 형식의 다운로드 예시입니다.

```sh
hf download JooYoon/riidolaya-shortclaim-next60-development \
  --type dataset \
  --revision c19c6c833b55391cc3accdcb8c50be4d6454ceb9 \
  --include "releases/next60-21-finite-v1/next60-development-twentyone/data/train.jsonl" \
  --local-dir ./next60-21
```

선택 파일은 **28,800바이트**이며 SHA-256은
`f8d9beb88393d2c1d2d8f690e366342157fd13bee25abb79078287e62c94b828`입니다.
처음 16행의 22,097바이트는 이전 16개 배포본과 정확히 같습니다.
[자료 사용 설명과 실제 검증](https://github.com/teamswyg/laya-tools/tree/36d7e86b14781221095bffacbf5f2769687c2140/experiments/short-claim/next60-development-twentyone)을 함께 읽을 수 있습니다.

[Go reader](https://github.com/teamswyg/laya-tools/tree/36d7e86b14781221095bffacbf5f2769687c2140/pkg/shortclaimdata)는 JSONL의 **한 행씩** 읽습니다. 행은 최대 16KiB, 후보는 최대 8개, 후보 가중치는 1이며 개발 역할만 받습니다. 다음 예시는 한 행이 `line`에 있을 때의 API 사용입니다.

```go
example, err := shortclaimdata.LoadDevelopmentRow(bytes.NewReader(line))
if err != nil {
    return err
}
input := example.Input()
supervision := example.Supervision()
```

`bytes`와 `github.com/teamswyg/laya-tools/pkg/shortclaimdata`를 가져옵니다. 이 호출은 모델·점수·학습을 실행하지 않습니다. `Input()`은 검증된 입력의 값 복사, `Supervision()`은 후보 순서의 라벨·가중치 배열 복사를 줍니다. 내부는 고정 배열과 불변 문자열을 보유하고 lock을 쓰지 않습니다. 이는 API의 자료 소유 방식이지 측정된 모델 속도 개선 주장이 아닙니다.

**특징에는 요청과 후보의 문장만 사용합니다.** 입력에 보관된 ID도 특징이 아닙니다. ID·출처·그룹·리비전·유한 범위·라벨·가중치는 추적이나 정답용으로 따로 둡니다. Reader가 구조를 통과시켰다는 사실만으로 새 라벨, 역할, 이용 권리나 학습 권한을 부여하지 않습니다.

## 무엇을 확인했나

[PR118](https://github.com/teamswyg/laya-tools/pull/118)은 정확한 소스 커밋 `0361fbaaf1f1a2741e205109eeab32310ebd3d8e`에서 [필수 CI 네 개](https://github.com/teamswyg/laya-tools/actions/runs/37088094521)를 통과했고, CI bot이 `36d7e86b14781221095bffacbf5f2769687c2140`으로 병합했습니다. 추가 CI는 저장 결과의 재비교, 자료 생성·실제 reader 대응과 소유 코드의 합성 실패 검사를 수행합니다. 원본 관측 worker를 다시 돌리거나 모델을 학습하는 검사가 아닙니다. 기존 Laya 실제 추론 CI 단계는 별도입니다.

HF 게시 커밋은 [`c19c6c833b55391cc3accdcb8c50be4d6454ceb9`](https://huggingface.co/datasets/JooYoon/riidolaya-shortclaim-next60-development/tree/c19c6c833b55391cc3accdcb8c50be4d6454ceb9)입니다. 고정 커밋의 소유 파일 295개와 payload 293개를 확인했습니다. 원격 파일 296개에는 HF가 관리하는 기존 `.gitattributes` 하나가 더 포함됩니다. 현재 인벤토리는 `FILE-MANIFEST.v5.json`과 `SHA256SUMS.v5`입니다. 이전 버전 체크섬은 해당 과거 태그의 역사 자료로 읽습니다.

Viewer는 HTTP 200, 총 21행, `partial=false`였고 순서와 모든 필드가 일치하며 잘린 셀이 없었습니다. 그 API 응답에는 커밋 필드가 없습니다. 따라서 viewer 확인은 현재 내용 확인이며, 고정 커밋의 파일 다운로드·바이트 검사와 구분합니다. 기존 2·3·7·16 요청 태그는 이동하지 않았습니다. [16개 배포본](https://huggingface.co/datasets/JooYoon/riidolaya-shortclaim-next60-development/tree/next60-16-finite-v1)은 요청 16개·라벨 47개·입력 80개·관측 236개인 이전 버전입니다.

이번에 더한 다섯 요청은 nil decoder 설정, 진단 writer 오류 전달, required annotation, context 사전 취소, 큰 정수 정밀도를 다룹니다. 원관측 69개 중 반환 67개와 panic 2개를 모두 보존했고, 유한 비교는 만족 42·불만족 21·판정 불가 6입니다. 진단 writer의 기본 후보는 반환을 확인할 수 없어 그 후보와 관측 4개를 학습 선택에서 제외했습니다. 이것이 전체 305관측과 선택 301관측의 차이입니다. 판정 불가를 부정 라벨로 바꾸지 않았으며, 채택한 부정 후보에는 알려진 유한 반례가 있습니다.

위치 편향도 남습니다. 항상 선택 인덱스 1을 고르면 요청 기준 `18/21≈85.7%`, 항상 부정을 고르면 후보 라벨 기준 `40/61≈65.6%`입니다. 서로 다른 분모의 산술 대조군이며 모델 정확도가 아닙니다. 후보 순서·어휘 대조군과 독립 검증이 필요합니다.

## 다음 작업과 경계

추가 두 요청인 bounded string slice와 Cobra 오류 결합은 최초 원본 관측과 저장 결과 비교를 마쳤고, Root가 유한 개발 요청으로 편입했습니다. 입력 10개·후보 세 개로 관측 30개가 정상 반환했고 panic은 0개입니다. 두 child는 각각 Start 1·Wait 1로 종료·회수했습니다. RSS는 각각 6,537,216·6,488,064바이트, 시간은 약 0.6513·0.4894초입니다. 시작과 지속 기록을 포함한 **수집 프로세스** 수치이며 모델·GPU 성능이 아닙니다.

두 참고 후보는 각 5입력에서 알려진 일치를 보였고, 각 비교 후보에는 알려진 반례가 있었습니다. 관측 비교는 만족 23·불만족 7·판정 불가 0입니다. 더 세부적인 조건 비교는 일치 125·불일치 15·확인 불가 1이며, 부정 후보의 확인 불가 코드 값을 알려진 반례와 별개로 보존했습니다. 현재 적격 개발 풀은 **23개 요청·67개 후보 라벨(긍정 23·부정 44)**입니다. 23행 파일 생성·reader 대응은 준비 중이며 HF에 게시된 고정 배포본은 위의 **21개 버전**입니다. 두 요청도 연결 그룹 77을 재사용하므로 독립 원천 평가가 아닙니다.

새 corpus Fit은 적격 의미 요청 30개 전에 시작하지 않습니다. 이후 60개 checkpoint, 주장하는 도메인별 보호 의미 요청 2,400개와 단순 대조군 대비 효용 5% 기준을 유지합니다. 기존 79개 corpus, 역사적 corpus Fit 3회·논리 모델 3개와 비활성 모델 상태는 그대로입니다. 실제 효용 검증을 통과하기 전 새 모델을 활성화하지 않습니다. 진행 내용은 [이슈19](https://github.com/teamswyg/laya-tools/issues/19)에서 확인할 수 있습니다.

자체 설명·주석·소유 소스는 Apache-2.0이며 원천의 완전한 고지는 원래 라이선스를 유지합니다. 미해결 과거 join 계보는 제외한 상태입니다. 이번 자료나 고지가 모든 모델 계보의 포괄적 이용 승인을 뜻하지 않습니다.

[첫 두 요청의 학습 자료](Native2-Training-KO) · [첫 원본 관측](Native2-Observation-KO) · [English](Next60-Development-EN)
