# uCompany — AI Organization OS

> **"AI 팀의 CEO가 되어 보세요"** — 목표 하나를 주면 CTO·PM·개발자·QA 역할의 AI가 계획하고, 승인받고, 나눠 만들고, 합치고, 검사하는 로컬 데스크톱 앱

![CEO 데스크(왼쪽)와 Office 화면(오른쪽): 두 개발자 AI가 각자 폴더에 할 일 앱을 만들고 QA가 검토한 목표](docs/images/app.png)

| 바로가기 | |
|---|---|
| 📐 [설계 문서 색인 (SDD)](sdd/00_index.md) | 도메인, 아키텍처, ADR 76건, AI 연동 규격 |
| 📊 [토큰 배수 측정 (WLG-091)](worklog/milestones/WLG-091.md) | Claude Code와 Codex CLI에 같은 업무를 맡긴 입력 토큰 비교 |
| 💾 [빌드 용량 정책](sdd/build-storage.md) | 누적 15.22 GiB였던 Rust 개발 빌드를 5 GiB 안으로 |
| 🧪 [수동 QA 절차](qa/MANUAL-QA.md) | 전용 Git 픽스처로 승인·재시작·결과를 확인하는 순서 |
| 🗂️ [작업 기록 색인](worklog/00_index.md) | 마일스톤별 근거와 다음 단계 |

개인 프로젝트 · 2026.10–2026.11 · **2026년 11월 잠정 중단** (아래 [진행 현황](#진행-현황))

---

## 무엇을 하나

여러 AI에게 일을 맡기면 계획·승인·인계·검증이 대화창과 손 확인에 흩어집니다. uCompany는 이 경계를 **상태와 기록이 남는 제품 흐름**으로 만들었습니다.

```
CEO 목표 → CTO 분석 → PM 계획 → CEO 승인 → 개발(격리된 작업 트리에서 병렬) → 통합 → 독립 QA → 완료 보고
                                     │                                              │
                                     └─ 파일·명령 범위 승인                         └─ 기준 미달이면 재작업 / CEO 결정 카드
```

| 단계 | 앱이 하는 일 |
|---|---|
| 목표 | `CEO 데스크`에서 목표를 적고 시작합니다. 목표는 만든 프로젝트(Git 저장소)에 묶입니다 |
| 계획 | PM이 업무와 완료 기준을 나누고, 읽을 근거 파일과 집중 검사를 지정합니다 |
| 승인 | 프로젝트 쓰기·명령 실행 범위를 CEO가 승인합니다. 권한 모드는 수동 / 오토 / 풀 오토 |
| 실행 | 서로 독립된 개발 업무는 **각자 Git worktree**에서 동시에 실행합니다 |
| 통합·QA | 승인된 파일만 합치고, 개발에 참여하지 않은 QA가 기준별로 검사합니다 |
| 결정 | 같은 기준으로 또 실패하거나 팀이 채울 수 없는 기준이면 CEO에게 결정 카드로 올립니다 |

`AI 연결`에서 로컬에 설치된 Codex CLI·Claude Code를 찾아 팀원에게 배정합니다. HTTP 모델(`/models` 응답에서 선택)은 텍스트 역할만 맡고 파일은 고치지 않습니다. `Office`에서는 픽셀 캐릭터로 팀원의 상태를 봅니다.

## 측정: Claude 입력 토큰은 왜 컸나

같은 수용 기준의 개발 업무를 Claude Code와 Codex CLI에 맡기고, 앱 기록과 CLI 세션 로그를 대조했습니다. 배수 = Claude 입력 토큰 ÷ Codex 입력 토큰.

| 측정 | Claude 입력 / 응답 수 | Codex 입력 / 응답 수 | 배수 |
|---|---|---|---|
| 레벨 4 (10월, 지침 전) | 2,874,251 / 28 | 870,626 / 17 | **3.30** |
| 레벨 5 (10월, 지침 전) | 3,556,941 / 25 | 840,393 / 15 | **4.23** |
| 할 일 앱 (11월, 앱 목표) | 183,875 / 4 | 109,050 / 5 | 1.69 |
| 고정 과제, 집중 지침 끔 (3회 중앙값) | 199,038 / 5 | 170,072 / 8 | 1.17 |
| 고정 과제, 집중 지침 켬 (5회 중앙값) | 241,581 / 6 | 171,138 / 8 | 1.41 |

- **원인 분해:** 10월에는 응답 횟수(약 1.7배)와 응답당 입력(2.0–2.5배)이 함께 컸습니다. 11월에는 응답 횟수 차이가 사라지고 응답당 입력 차이(약 1.8–2.1배)만 남았습니다.
- **지침 효과는 확인하지 못했습니다.** 끔·켬의 차이가 실행 간 편차(Claude 15.5만–29.8만)보다 작았습니다. 결과를 그대로 기록했습니다.
- **품질 조건:** 11월 측정은 모두 첫 QA 또는 숨은 합격 시험을 통과했습니다(앱 2/2, CLI 16/16, 선언 밖 변경 0).
- 도구: 측정 실행기 [`token_bench.rs`](src-tauri/src/token_bench.rs)는 앱이 개발자에게 보내는 요청문과 호출 경로를 그대로 쓰고, [`collect.mjs`](scripts/token-bench/collect.mjs)가 세션 로그에서 응답 횟수·캐시·입력을 집계합니다.

| 원래 흐름 | 바꾼 흐름 |
|---|---|
| ![원래 AI 작업 흐름](analysis/blog/images/02-before-flow.png) | ![바꾼 AI 작업 흐름](analysis/blog/images/04-after-flow.png) |

## 빌드 용량: 15.22 GiB → 4.05–4.28 GiB

Rust 개발 빌드가 누적 15.22 GiB까지 커졌습니다. 4 GiB를 넘으면 7일 지난 증분 캐시를 정리하고, 앱 코드는 줄 번호 디버그 정보만, 의존성은 디버그 정보 없이 빌드하도록 바꿨습니다. `build → test → build` 뒤 4.05–4.28 GiB로 5 GiB 예산 안에 머물렀고, 입력을 바꾸지 않은 재빌드의 용량 증가는 0 GiB였습니다. 15.22 GiB는 여러 빌드가 쌓인 상태라 절감률로 계산하지 않습니다. → [build-storage.md](sdd/build-storage.md)

---

## 아키텍처

```mermaid
flowchart LR
  subgraph UI["프론트엔드 (v4 · TypeScript · Vite)"]
    DESK["CEO 데스크"] & OFFICE["Office"] & CONN["AI 연결"] & PROJ["프로젝트"]
  end
  subgraph CORE["Tauri 백엔드 (Rust)"]
    ENG["engine<br/>목표 → 업무 → 승인 → 실행 → 통합 → QA"]
    PERM["permissions<br/>권한 모드 · 승인 범위"]
    PROV["provider<br/>CLI 어댑터 · HTTP 모델"]
    GIT["git_bootstrap<br/>프로젝트 · worktree"]
    DB[("storage<br/>SQLite")]
  end
  UI -- "Tauri 명령" --> ENG
  ENG --> PERM & PROV & GIT & DB
  PROV --> CX["Codex CLI"] & CC["Claude Code"] & HTTP["HTTP 모델"]
```

- **조직 상태는 SQLite 한 곳에.** 목표·업무·승인·결과가 모두 기록되어 앱을 다시 켜도 이어 갈 수 있습니다(시작 전 단계까지).
- **AI 도구는 어댑터 뒤에.** 외부 프로세스 어댑터는 프로토콜 v1의 `initialize`·`send_task`를 지원합니다.
- **결정은 ADR로.** 76건의 결정 기록이 [`sdd/architecture/decisions/`](sdd/architecture/decisions/)에 있습니다.

## 빠른 시작

필요한 것: Node.js 22, Rust 1.89 이상, Git, [Tauri 2 사전 요구 사항](https://v2.tauri.app/start/prerequisites/) (Windows는 WebView2와 Visual Studio C++ Build Tools).

```powershell
# Windows: 사전 요구 사항 확인 후 Vite 서버와 데스크톱 앱을 함께 실행 (설치는 하지 않음)
.\scripts\start-windows.ps1 -CheckOnly
.\scripts\start-windows.ps1
```

```sh
npm ci
npm run build
cd src-tauri
cargo test --locked
cargo run --locked
```

`UTOPIA_DATA_DIR`을 지정하면 시험용 SQLite를 따로 씁니다. Ubuntu 24.04는 `bash scripts/verify-ubuntu.sh`로 빌드·시험할 수 있지만 GUI 실행은 아직 검증하지 않았습니다.

## 검증

- Rust 시험 271개(`#[test]`), 2026-11-17 측정 당시 255개 통과
- 측정 집계 스크립트 시험 4개, `cargo clippy --all-targets` 경고 0
- Windows 백엔드 수용 시험: Codex CLI 세션 2개 동시 실행 → 파일 통합 → Node 시험 3개 → 읽기 전용 Codex QA 검토까지 통과

## 저장소 구조

```
src-tauri/src/     Rust 백엔드: engine · permissions · provider · storage · token_bench …
v4/                현재 프론트엔드 (v3는 프리셋 설정이 없는 같은 컨트롤러)
sdd/               설계 문서: 도메인, 아키텍처, ADR, AI 연동
worklog/           마일스톤별 작업 기록 (WLG-NNN)
analysis/          측정 분석 HTML과 그림
qa/                수동 QA 절차
scripts/           실행·검증·측정 스크립트
tests/             픽스처, 모의 어댑터, token-bench 과제
```

## 진행 현황

- [x] 목표 → 계획 → 승인 → 병렬 실행 → 통합 → 독립 QA 흐름 (백엔드)
- [x] Codex CLI·Claude Code·HTTP 모델 연결, 권한 모드
- [x] 입력 토큰 배수 측정과 원인 분해, 빌드 용량 정책
- [ ] Tauri 앱 안에서 승인부터 보고까지 전 과정 검증
- [ ] 이벤트 스트리밍·취소·세션 이어 가기
- **2026-11 잠정 중단.** 같은 흐름을 기존 도구(Orca 등)로 운영해 본 뒤, 역할 조직 앱이 따로 필요한지 다시 판단합니다.

## 한계

- 토큰 측정은 **업무 배정 판단용**입니다. 모델·토크나이저·CLI 기본 문맥의 영향은 분리하지 못했고, 입력 토큰은 청구 비용이나 구독 한도와 같지 않습니다.
- 개발 업무만 비교했습니다. 할 일 앱 목표 전체에서는 CTO·PM·QA 입력(약 75만)이 개발 두 업무(약 29만)보다 컸습니다.
- 앱을 다시 켰을 때 이어 가기는 업무가 시작되기 전 단계에서만 됩니다.

Pixel Agents 저작권 표시는 [third_party/PIXEL_AGENTS_LICENSE.txt](third_party/PIXEL_AGENTS_LICENSE.txt)에 있습니다.
