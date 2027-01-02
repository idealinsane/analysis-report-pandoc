# 다이어그램

## 원고에서 입력을 만든다


- `report.md`의 본문이 의미의 기준이다. `diagram-needs.md`, `.mmd`, `.config.json`은 원고에서 파생한 작업 입력이며 원고보다 우선하지 않는다.
- 노드·관계·방향·순서·대안 상태·강조 대상은 원고의 해당 절에서 뽑는다.
  - 역할 관계도: `roles.description`, `roles.basis`
  - 전체 자산 토폴로지: `topology.description`, `events[].asset`, `events[].time`, 분석 단계 순서
  - 질문 판단 근거도: `questions[].question`, `answer`, `basis`, `history[].hypotheses`, `selected_hypothesis`, `hypothesis_result`, `next_hypothesis`, `judgment`, `reason`, `experiment`, `result`, `failure`, `limit`, `reassessment`
- 원고에 없는 노드·관계를 추가하거나, 원고의 핵심 관계를 도식에서 빼지 않는다. 배치·모드·색·라벨 규칙은 DDS 문서에서 정한다.
- 원고를 수정하면 같은 변경을 DDS 입력에 반영하고 SVG를 다시 생성한다. 완성된 SVG만 고쳐 원고와 도식을 맞추지 않는다.
- 전체 자산도는 Layer 1 자산 구조 위에 Layer 2 정보·이동을 `layers`로 겹치고, 같은 머신의 여러 서비스는 `free` 모드의 `groups` 박스 하나로 묶는다. Layer 2는 `events`, `questions`, `history`와 `topology.description`의 정보 획득·횡적 이동에서 뽑고, DDS 입력의 `layers.annotations`·`layers.order`로 옮긴다. 표현은 도식의 밀도와 설명 방식에 따라 `layers.presentation.kind`를 고른다. 분석 단계가 여러 자산에 퍼지거나 같은 자산에 겹쳐 지시선이 복잡해지면 `badges`, 주석이 적고 자산 가까이에 긴 설명을 두거나 지시선 방향이 의미를 가지면 `cards`를 쓴다.
- Layer 1의 자산 표시는 확인 시점에 맞춘다. 명령 실행 전에는 IP·URL 등 초기 식별자를 쓰고, Layer 2 주석에서 `hostname` 등으로 확인된 이름을 처음 소개한다.
- `diagram-needs.md`는 원고에서 뽑은 요구를 정리한 메모다. 원고와 충돌하면 원고를 고친 뒤 `diagram-needs.md`와 DDS 입력을 다시 만든다.

`diagram-design-system`을 따르고 공식 변환기로 `.svg`와 `.excalidraw`를 생성한다. SVG를 손으로 고치지 않는다.

**세부 흐름 도식 템플릿.** 현재 보고서의 작은 흐름은 정보 수집 → 가설 추출 → 우선순위 정리 → 가설 시도와 성공·실패 판정 → 성공 시 정보 수집으로 복귀하는 구조로 표현한다. 템플릿 도식은 [report-detail-flow.svg](../docs/images/report-detail-flow.svg), 입력은 `docs/diagrams/report-detail-flow.mmd`와 `report-detail-flow.config.json`에 둔다. 실제 보고서에서는 `history[]`의 `hypotheses`, `selected_hypothesis`, `hypothesis_result`, `next_hypothesis`, `experiment`, `result`를 기준으로 가설과 분기 결과를 바꾼다.

- 관계도는 `topology`를 우선한다. 전체 자산도는 `free` 모드에서 `layers`와 같은 머신 서비스 `groups`를 쓰고 표현은 상황에 맞게 고른다. 판단 근거는 `flow`로 그리며, 관측 기록에서 추론과 대표 답으로 이어지는 경로와 기각·보류 대안을 한 도식에 둔다. 판단 하나당 도식 하나이며, 대안 상태는 노드 라벨에 적는다.
- `layers.presentation.kind: "badges"`는 `layers.order`의 1, 2, 3 번호를 해당 자산 사각형의 좌측 상단에 붙인다. 좌측 상단이 이미 붙은 배지·다른 요소와 겹치면 가장 가까운 다른 모서리나 바깥쪽에 둔다. 단계 설명은 도식 옆이나 아래의 번호순 목록으로 두고 지시선을 연결하지 않는다. 순서 화살표도 쓰지 않는다. `cards`는 카드와 지시선을 쓰며 `layout: "chronological"` 같은 카드 전용 설정은 `presentation` 안에만 둔다.
- 주 경로 밖 노드가 없는 `flow`에는 `분기 · 대안` 레인을 그리지 않는다.
- 보고서에 `해석할 때 주의할 점` aside를 되살리지 않는다.
- 기본은 흑백·회색이다. 강조 대상만 파랑 `#1864ab`·빨강 `#c92a2a` 계열을 쓴다.
- 자산 경로가 아닌 실행 준비 실패·검증·보고 마감은 전체도에 넣지 않는다. 본문 분석 단계나 교훈에 둔다.
- 만들어진 도식 파일은 `diagrams/`에 두고 YAML의 `figure`로 연결한다. 같은 이름의 기존 파일을 덮어쓰지 않는다.
