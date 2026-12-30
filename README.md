# 3-1 코딩 없이 내 일을 대신해 주는 AI 에이전트 만들기

> 쉼표역 문의 자동 분류 워크플로우 (n8n · 미션 3-1)

Google Sheets `쉼표역_가상문의_테스트`의 `전체문의` 탭에 새 문의가 추가·수정되면 **1분 간격**으로 감지해, 문의 유형에 따라 두 개의 결과 탭으로 자동 분류하는 n8n 노코드 워크플로우입니다.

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
| 상태 | **Published** (게시 완료, 2026-12-23 22:58 KST) |
| 버전 | `Version f22adde5` |
| 설명 | `일반문의_추천요청 기준열(제출시각) 설정 완료` |
| 실행 주기 | 1분마다 (`everyMinute` 트리거) |

게시 상태이므로 `전체문의` 탭에 새 문의 행이 추가·수정되면 1분 안에 자동으로 분류되어 각 결과 탭에 반영됩니다. 내보낸 JSON의 `active` 값도 `true`로 반영되어 있습니다.

## 실행 화면

**1. 수정 후 실행 성공 — 모든 노드 `Node executed successfully`**

![n8n 워크플로우 수정 후 실행 성공 화면](screenshots/01_workflow_executed.png)

**2. 게시(Publish) 완료 — 우측 상단 `Published` 상태**

![n8n 워크플로우 게시 완료 화면](screenshots/02_workflow_published.png)

## 파일 구조

| 파일 | 설명 |
|---|---|
| `README.md` | 제출 요약 문서 (이 파일) |
| `workflow/n8n_workflow_published.json` | 게시 상태를 반영한 n8n 워크플로우 JSON (n8n에서 Import 가능) |
| `screenshots/01_workflow_executed.png` | 수정 후 수동 실행 성공 화면 캡처 |
| `screenshots/02_workflow_published.png` | 게시(`Published`) 완료 화면 캡처 |
