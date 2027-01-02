# analysis-report-kit

자산 토폴로지 위의 분석 단계 큰 흐름 안에 분석 단계별 판단의 작은 흐름을 붙여, 분석 과정과 근거를 하나의 보고서로 빌드하는 도구입니다.

## 보고서 형식

![큰 흐름 안에 들어가는 작은 흐름](docs/images/report-structure.svg)

큰 흐름은 자산 토폴로지 위에 확인된 분석 단계와 그 순서입니다. 작은 흐름은 각 분석 단계 안에서 확보한 정보의 조합, 실제 검토한 가설과 선택 이유, 시도와 결과, 확인된 실패 원인·한계, 재평가의 이력입니다. 작은 흐름은 큰 흐름과 따로 떨어진 순환도가 아니라 해당 분석 단계 아래에 붙습니다. 기록에 없는 가설·실패·이동·의도는 넣지 않습니다.

![보고서 세부 흐름 도식 템플릿](docs/images/report-detail-flow.svg)

세부 흐름 도식은 정보 수집 뒤 가설을 세우고 우선순위를 정해 시도·판정하며, 성공한 결과를 다시 정보 수집으로 돌려보내는 보고서 작성 템플릿입니다. 실제 보고서의 가설·결과·우선순위는 `history[]`의 기록에 맞춰 바꿉니다.

## 도구 구조

![보고서 작성과 빌드 구조](docs/images/report-kit-flow.svg)

| 단계 | 위치 | 역할 |
|---|---|---|
| 원고 | `report.md` | YAML에 분석 내용, 분석 단계·질문·판단 이력, 확인 자료를 적고 `diagrams/`의 도식을 참조합니다. |
| 도식 | `diagrams/` | Diagram Design System(DDS)으로 만든 SVG와 Excalidraw, 입력 파일을 보관합니다. `report.md`의 `figure`가 SVG를 가리킵니다. |
| 빌드 | `assets/` | 새 보고서에 복사하는 시작 원고, Pandoc 템플릿, 인쇄용 CSS, `build.cjs`가 있습니다. `build.cjs`가 원고와 도식을 PDF로 빌드합니다. |
| 출력 | `output/` | 최종 보고서인 `report.pdf`를 만듭니다. |

분석 데이터를 바탕으로 보고서 원고를 작성하고, 원고에서 필요한 도식의 유형과 노드·관계·순서·강조를 명세로 추출합니다. DDS는 명세를 SVG와 Excalidraw로 렌더링합니다. 빌드 스크립트는 원고와 완성된 SVG를 PDF로 빌드하며 DDS를 직접 실행하지 않습니다.

## 실행

`assets/`를 새 보고서 폴더에 복사하고 `start.md`를 `report.md`로 바꾼 뒤 YAML을 채웁니다.

```sh
mkdir my-report
cp -R assets/. my-report/
cd my-report
npm ci --ignore-scripts --no-audit --no-fund
node build.cjs report.md
```

Node.js 20 이상, Pandoc, Chrome 또는 Chromium이 필요합니다. 실행 파일 위치를 자동으로 찾지 못하면 `PANDOC`과 `CHROME_PATH`를 설정합니다.

`SKILL.md`는 파이프라인 결과 보고서와 수동 분석 보고서의 작업 경로를 먼저 구분합니다. `agents/report-writer.md`는 보고서 작성 에이전트의 입력·산출물·절차를 정의하고, `references/workflows/`에 두 경로의 절차와 수동 분석 인터뷰 방식이 있고, `references/`에 공통 원칙, 문장·표현 규칙, 용어와 배경 설명 규칙, 구조 항목별 필드 규칙, 완료본 검사 기준이 있습니다. 확인 자료의 원본은 `evidence/`에 둡니다.
