# 3-1 코딩 없이 내 일을 대신해 주는 AI 에이전트 만들기

> 쉼표역 문의 자동 분류 워크플로우 (n8n · 미션 3-1)

![색깔 Sticky Note를 적용한 n8n 워크플로우 (게시 완료)](screenshots/02_workflow_published.png)

Google Sheets `쉼표역_가상문의_테스트`의 `전체문의` 탭에 새 문의가 추가·수정되면 **1분 간격**으로 감지해, 문의 유형에 따라 두 개의 결과 탭으로 자동 분류하도록 만든 n8n 노코드 워크플로우입니다.

## 개요

| 단계 | 동작 |
|---|---|
| ① 트리거 | **Google Sheets Trigger** — `쉼표역_가상문의_테스트` › `전체문의` 탭을 1분마다(`everyMinute`) 확인해 새 행 추가·수정 감지 |
| ② 분기 | **If** — `문의유형_참고` 값이 `불만개선`이면 **참(true)**, 아니면 **거짓(false)** |
| ③ 참(true) | **Append row in sheet** — `긴급알림_불만개선` 탭에 새 행 추가, `알림여부` = `긴급확인필요` |
| ④ 거짓(false) | **Append or update row in sheet** — `일반문의_추천요청` 탭에 행 추가 또는 업데이트, 기준 열 `제출시각`, `비고` = `일반접수입력` |

- `긴급알림_불만개선` 매핑: `제출시각`, `출발역`, `만족도점수`, `알림여부`(고정값 `긴급확인필요`), `AI_요약` ← `문의내용`
- `일반문의_추천요청` 매핑: `제출시각`, `출발역`, `AI_요약` ← `문의내용`, `비고`(고정값 `일반접수입력`). `제출시각`이 같은 문의는 새 행을 만들지 않고 기존 행을 갱신합니다.

## 워크플로우 구성

| # | 노드 이름 | 종류 | 역할 |
|---|---|---|---|
| 1 | `Google Sheets Trigger` | `n8n-nodes-base.googleSheetsTrigger` | `전체문의` 탭의 행 추가·수정을 1분마다 감지 (`everyMinute`) |
| 2 | `If` | `n8n-nodes-base.if` | `문의유형_참고` == `불만개선` 조건으로 두 갈래 분기 |
| 3 | `Append row in sheet` | `n8n-nodes-base.googleSheets` (`append`) | 참(true): `긴급알림_불만개선` 탭에 행 추가 (`알림여부`: `긴급확인필요`) |
| 4 | `Append or update row in sheet` | `n8n-nodes-base.googleSheets` (`appendOrUpdate`) | 거짓(false): `일반문의_추천요청` 탭에 행 추가/업데이트 (기준 열 `제출시각`, `비고`: `일반접수입력`) |

```
Google Sheets Trigger ──▶ If ──true──▶ Append row in sheet          (긴급알림_불만개선)
                               └─false─▶ Append or update row in sheet (일반문의_추천요청)
```

보기 쉽도록 실행에는 영향이 없는 **색깔 Sticky Note 3개**를 단계별로 얹었습니다. 노드 4개의 설정과 연결은 그대로입니다.

| 색 | 감싸는 노드 | 메모 내용 |
|---|---|---|
| 노랑 | `Google Sheets Trigger` | `## ① 새 문의 감지` — 1분마다 `전체문의` 탭 확인 · 새 행이 추가·수정되면 실행 |
| 파랑 | `If` | `## ② 문의 분류` — `불만개선` 여부 판단 · 참 → 긴급알림 탭 · 거짓 → 일반문의 탭 |
| 초록 | `Append row in sheet`, `Append or update row in sheet` | `## ③ 시트에 저장` — 참 → `긴급알림_불만개선` 탭에 추가 · 거짓 → `일반문의_추천요청` 탭 추가·수정 · 알림여부: `긴급확인필요` · 기준 열: `제출시각` |

## 트러블슈팅 및 해결 기록

| 항목 | 내용 |
|---|---|
| 발생 시각 | 2026-12-23 22:32 KST (수동 실행 `ID#5`) |
| 증상 | `Append or update row in sheet` 노드에서 실행 실패 |
| 오류 메시지 | `` `columns.matchingColumns` is required for the Append or Update Row operation `` |
| 원인 | `Append or Update Row` 작업은 어떤 열을 기준으로 기존 행을 찾을지(`Column to match on`) 지정해야 하는데, 그 값이 비어 있었음 |
| 해결 | 노드 설정에서 **`Column to match on`** 을 **`제출시각`** 으로 지정하고 저장 → 재실행 |
| 결과 | `Node executed successfully` — 1개 항목 정상 반영 (`출발역`: `서울역`, `비고`: `일반접수입력`), 전 노드 초록 체크 |
| JSON 반영 | `Append or update row in sheet` 노드의 `parameters.columns.matchingColumns` = `["제출시각"]` |

## 게시(자동 실행) 상태

| 항목 | 값 |
|---|---|
| 상태 | **Published** (게시 완료, 2026-12-30 17:59 KST) |
| 버전 | `Version 378d4fda` — 표시명 `3단계 색깔 메모 꾸미기` |
| 설명 | `① 감지 · ② 분류 · ③ 저장 색깔 Sticky Note 3개 추가 (노드 로직·연결 변경 없음)` |
| 실행 주기 | 1분마다 (`everyMinute` 트리거) |

게시 상태라 자동 실행이 켜져 있고, 내보낸 JSON의 `active` 값도 `true`입니다. 다만 2026-12-28 자동 실행 기록에서는 아래 **한계 기록**에 적은 것처럼 클라우드 공용 연동의 호출 한도(403) 때문에 첫 노드 `Google Sheets Trigger`에서 실패했습니다. 손으로 실행(`Execute workflow`)한 것은 정상 동작했습니다.

## 실행 화면

**1. 수정 후 실행 성공 — 모든 노드 `Node executed successfully`** (2026-12-23, 색깔 메모를 얹기 전 화면)

![n8n 워크플로우 수정 후 실행 성공 화면](screenshots/01_workflow_executed.png)

**2. 게시(Publish) 완료 — 색깔 Sticky Note 3개를 얹은 화면, 우측 상단 `Published` 상태** (2026-12-30)

![색깔 Sticky Note를 적용한 n8n 워크플로우 게시 완료 화면](screenshots/02_workflow_published.png)

## 한계 기록

실제로 돌려 보며 확인한 한계와 아직 해결하지 못한 부분입니다. 자세한 내용은 [LIMITATIONS.md](LIMITATIONS.md)에 정리했습니다.

| # | 항목 | 확인한 내용 | 개선 방향 |
|---|---|---|---|
| 1 | 클라우드 공용 연동 호출 한도 (403) | 2026-12-28 자동 실행 기록을 확인했을 때 최근 실행 80건(2026-12-25~12-28)이 첫 노드 `Google Sheets Trigger`에서 Google Drive API 분당 요청 한도 초과(403)로 실패했습니다. 1분마다(`Every Minute`)로 설정했지만 실제로는 매시 정각 무렵에만 호출이 시도되는 제한도 보였습니다. 워크플로우 로직 자체와 수동 실행·게시는 정상입니다. | `Schedule Trigger` + 시트 조회 방식으로 바꾸거나, 개인 Google OAuth 프로젝트/API 키로 연결을 분리해 확인해 볼 예정입니다. |
| 2 | 긴급 알림 탭 중복 저장 가능성 | `일반문의_추천요청` 탭은 `제출시각`을 기준으로 추가·수정(`Append or update`)을 해 중복을 줄이지만, `긴급알림_불만개선` 탭은 `Append row` 방식이라 같은 문의가 다시 처리되면 줄이 중복으로 쌓일 수 있습니다. | 문의 고유 번호(또는 제출시각 기준) 중복 방지 로직을 추가할 예정입니다. |
| 3 | 단순한 텍스트 일치 기반 분류 | `If` 노드가 `문의유형_참고` 열 값이 `불만개선`과 정확히 같은지만 판단합니다. 오타·띄어쓰기 차이·다른 표현이나 복합 문의(불만+추천)는 정확히 나누지 못합니다. | 텍스트 정리나 AI 분류 노드 추가를 검토할 예정입니다. |
| 4 | 외부 알림 미연동 및 무료 체험 한계 | 현재는 긴급 문의에 `긴급확인필요` 값을 시트에 기록하는 데까지 구현했고, 이메일·문자·슬랙 같은 실제 실시간 알림 발송은 아직 연결하지 않았습니다. n8n Cloud 무료 체험 기간이 끝나면 자동 실행이 멈출 수 있습니다(2026-12-30 기준 체험 기간 8일 남음 확인). | 이메일·슬랙 알림 노드를 붙이는 방안과 체험 기간 이후 실행 방법을 함께 검토할 예정입니다. |

## 파일 구조

| 파일 | 설명 |
|---|---|
| `README.md` | 제출 요약 문서 (이 파일) |
| `LIMITATIONS.md` | 한계 기록 (실제로 확인한 한계와 개선 방향) |
| `workflow/n8n_workflow_published.json` | 게시 상태를 반영한 n8n 워크플로우 JSON (n8n에서 Import 가능, 게시 버전 `378d4fda`, Sticky Note 3개 포함) |
| `screenshots/01_workflow_executed.png` | 수정 후 수동 실행 성공 화면 캡처 |
| `screenshots/02_workflow_published.png` | 게시(`Published`) 완료 화면 캡처 (색깔 Sticky Note 3개 적용본) |
