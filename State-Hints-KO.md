# 라벨·이모지·상태 힌트 사용하기

[English](State-Hints-EN) · [전체 한글 사용법](https://github.com/teamswyg/laya-tools/blob/403e24256e903341987c20d3bf770f8fb9b30b80/docs/state-hints.ko.md) · [개선 이슈 #155](https://github.com/teamswyg/laya-tools/issues/155)

현재 목표는 뤼이도의 내용을 적은 비용으로 분류해 라벨·이모지·작업 상태를 제안하는 것입니다. 모델이나 추론 수준을 낮추는 기능을 확장하지 않습니다. 사람과 에이전트는 같은 Go 명령과 JSON을 사용할 수 있습니다.

```sh
riidolaya state-hint --text "이 작업을 취소해 주세요." --json
riidolaya state-hint --model ./statehint.rsh --jsonl < requests.jsonl
```

모델을 지정하지 않으면 학습하지 않은 규칙을 사용합니다. 출력의 `intent`는 여덟 가지 의미 중 하나이고 `emoji_code`는 표시용 코드입니다. 선택적인 `context`에는 현재 라벨 후보·상태·버전·이벤트 정보를 넣습니다. 현재는 `mode:shadow`, `mutation_executed:false`이며 실제 API·반응·알림을 실행하지 않습니다. JSON의 `trusted:true` 자체는 권한이나 사실 증명이 아닙니다.

Go 모델은 실제 지도학습한 32,960바이트 모델입니다. 400개 합성 개발 평가에서 317개가 맞았으며 한국어 85%, 영어 73.5%였습니다. 다만 완료 보고 50개를 전부 진행 보고로 잘못 분류했습니다. 신뢰도 0.9 이상인 비모호 결과136개는 이 개발 자료에서 모두 맞았지만, 운영 정확도나 독립 평가를 뜻하지 않습니다. 같은 짧은 문장의 따뜻한 상태 반복 점수 계산은 약2µs였으며 JSON·상태 계획·시작·전체 메모리는 제외됩니다.

Laya 원본의 마지막 선형층1,025개도 실제 MPS에서 파인튜닝했습니다. 동결된 앞부분과 저장·재로딩을 확인했지만, 정답은 전후148/400으로 늘지 않았고 한국어는12.5%였습니다. 4,252바이트 파일은 전체 Laya를 필요로 하는 파라미터 교체본이며 단독 저메모리 모델이 아닙니다.

데이터2,400개는96언어별 템플릿·48개 개념 쌍의 허구 변형입니다. 실제 사용자 데이터나 독립 제품 정답2,400개가 아닙니다. 두 모델 모두 개발용이며 운영 상태 변경에 채택하지 않았습니다. 다음 단계는 새 평가 구간, 완료/진행 구분, multilingual 비교 및 신뢰할 수 있는 adapter의 shadow 관측입니다.

[PR #154](https://github.com/teamswyg/laya-tools/pull/154) · [소스 CI](https://github.com/teamswyg/laya-tools/actions/runs/37411487405)

개발 모델 파일: [Go v0.1](https://huggingface.co/JooYoon/riidolaya-statehint-go-v0.1/tree/7364903b1ed7798cef21e896a079da3ee5f2d415) · [Laya 최종층 v0.1](https://huggingface.co/JooYoon/riidolaya-statehint-laya-scorer-v0.1/tree/e6a8603cd53f1340a97373675dde2fbc31e85fc0). 게시한31파일 전체를 다시 내려받아 바이트·SHA를 대조했습니다. CI 통과 후 봇이 동일 소스 트리를 병합했습니다. 모델 파일은 GitHub에 올리지 않았습니다.
