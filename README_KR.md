# CALF

> **상태 안내**: 기존 `calf.vibepackr.com` 도메인은 종료되었으며, 현재 데스크톱 IDE 및 3-Tier 서명 SDK 개발은 [`VibePakcr/CALF_CodeWorks`](https://github.com/VibePakcr/CALF_CodeWorks)([제품 쇼케이스](https://lab.vibepackr.com/codeworks/) · [VibePackr 플랫폼](https://www.vibepackr.com/))에서 이어집니다. 기존 `v1.9.26` Workbench 및 `v1.8.25` Harness 릴리스 바이너리는 [GitHub Releases](https://github.com/VibePakcr/CALF/releases)에서 계속 내려받을 수 있습니다.

과거 장애의 정답·미래 자료를 분리하고 진단과 보고서를 별도 평가합니다. 가설·반례·대안을 실제 네이티브 CHECK에 결속하며, 명시적으로 등록한 이벤트로 지정 관리 작업만 재개합니다. 중복·만료 이벤트와 중단 후 불확실한 재실행을 차단합니다. 기존 기록·계약·설정과 작업별 고정 실행기를 보존합니다. [Workflow guide](WORKFLOW_HARDENING_KR.md)

Under Patch 2026-11-17 · Mac의 신뢰 브로커와 별도 Linux 호스트를 연결하는 선택형 Rust 작업 위임입니다. 고정 저장소 읽기 조회·정확한 티켓·로컬 확인·일회성 권한·최소 결과를 제공합니다. 기존 기록·계약·설정·진행 작업 런타임을 보존합니다. [오프라인 매뉴얼](https://github.com/VibePakcr/CALF/releases/download/v1.9.26/CALF_mannual.html)

Under Patch 2026-11-16 · 버전 번호 유지. 객체·공통/타입별 속성·관계의 도메인과 범위·제약 적용 시점을 [명세](ONTOLOGY_MODEL_KR.md)와 [JSON](ONTOLOGY_MODEL.json)으로 제공합니다. Rust 검증기와 필드 정의를 공유하며 모든 기록 추가 경로에서 철회 기록 재승격을 차단합니다. 기존 기록 형식·계약·설정·작업 런타임은 유지합니다.

**Controlled Agent Lifecycle Framework**

AI에게 맡긴 작업이 어디까지 됐는지 확인하세요. CALF에서 요청 내용과 바뀐 파일, 검사 결과를 함께 보고 멈춘 작업을 이어갈 수 있습니다.

Codex·Antigravity·Claude Code와 함께 사용하는 가벼운 워크벤치입니다. Rust와 Tauri로 만들었으며 macOS·Windows·Linux에서 무료로 사용할 수 있습니다.

[CodeWorks 쇼케이스](https://lab.vibepackr.com/codeworks/) · [VibePackr](https://www.vibepackr.com/) · [다운로드](DOWNLOADS.md) · [설치](INSTALL_KR.md) · [오프라인 매뉴얼](https://github.com/VibePakcr/CALF/releases/download/v1.9.26/CALF_mannual.html) · [플랫폼 가이드](https://www.vibepackr.com/guide/) · [English](README.md)

## 온톨로지 근거 탐색

현재 안내: Harness **1.8.25** · Workbench **1.9.26** · SDK **0.2.11**.

작업 하나의 근거 그래프, 오래된 기록 검색·페이지 이동, 주변·역참조·경로 탐색과 직접·간접 영향 후보를 읽기 전용으로 확인합니다. 기존 기록·계약·설정과 작업 실행을 보존합니다. [사용법](ONTOLOGY_GUIDE_KR.md)

## 연결된 작업과 상태 조회 · 1.9.20

Harness **1.8.23** · Workbench **1.9.20**. 명시적으로 연결한 호스트 작업을 카드와 상세 상태에서 읽고 최신 응답을 따라갑니다. 쓰기 잠금과 조회가 겹쳐도 원본 기록을 보존하고 현재 미확인 상태를 유지합니다. [변경 안내](HOST_TASKS_PATCH_KR.md)

## 화면과 상태 조회를 다듬었습니다

좌측 메뉴 화면이 뒤쪽 버튼과 겹치지 않도록 정리했습니다. 보관된 작업 상태는 원래 런타임으로 조회하고 과거 결과와 현재 관측을 구분합니다. 기존 기록·계약·설정은 그대로 유지합니다. [이번 변경 사용법](UI_STATUS_PATCH_KR.md)

## 처음이라면 Workbench로 시작하세요

1. [운영체제별 Workbench](https://github.com/VibePakcr/CALF/releases)(또는 [Downloads](DOWNLOADS.md))를 받아 새 폴더에 압축을 풉니다.
2. 앱을 열고 작업 폴더와 평소 쓰던 AI를 선택합니다.
3. 원하는 결과와 그대로 둘 것을 적습니다. 안내에 따라 프로젝트의 검사 도구가 준비됐는지 확인하고 작업을 제출합니다.

[설치 안내](INSTALL_KR.md), [오프라인 EN/KR 매뉴얼](https://github.com/VibePakcr/CALF/releases/download/v1.9.26/CALF_mannual.html), [VibePackr 사용·설치 가이드](https://www.vibepackr.com/guide/)에서 순서대로 따라갈 수 있습니다.

![Workbench 1.9.16 첫 작업 안내](ui-macos-first-task.png)

Workbench 1.9.16의 첫 작업 화면입니다. [Windows·Linux 화면](UI_GUIDE_KR.md)도 볼 수 있습니다.

## 같은 수정을 반복해서 요청하고 있다면

이전 작업에서 남긴 수정 사항을 다음 요청의 제안으로 꺼내 쓸 수 있습니다. 직접 추가하고, 필요 없으면 되돌리세요. 기존에 쓴 문구와 작업의 검사 기준은 유지됩니다.

![기존 문구 뒤에 제안을 추가한 실제 Workbench 1.9.18 화면](guidance-add-1.9.18.jpg)

[추가·되돌리기 따라 하기](REQUEST_GUIDANCE_KR.md) · [최신 오프라인 영·한 매뉴얼 받기](https://github.com/VibePakcr/CALF/releases/download/v1.9.26/CALF_mannual.html)

## 자료는 자동으로 연결합니다

기본 지식은 별도 설정 없이 사용합니다. 개인 자료를 더하려면 **Engineering knowledge → Add a material folder…**에서 Markdown·텍스트 폴더를 한 번 선택하세요. 검사·검색 색인·새 작업 연결은 CALF가 처리합니다. [자세한 안내](ENGINEERING_KNOWLEDGE_KR.md)


## 이런 일을 할 수 있습니다

- **바뀐 파일 살펴보기.** Diff에서 변경 내용과 해당 파일의 검사 결과를 함께 봅니다.
- **확인이 필요한 작업 찾기.** 현재 상태와 이전 결과, 다음에 할 일을 확인합니다.
- **멈춘 작업 이어가기.** 이전 시도를 남겨두고 준비가 되면 Resume으로 재개합니다.
- **필요한 자료 찾기.** Repository Intelligence에서 지난 결정을 찾고, Engineering knowledge에서 개발 자료를 참고합니다.

Repository Intelligence는 CALF에 기본으로 포함돼 있습니다. GCN/MCL로 작업 순서와 바꿀 파일, 검사 항목을 정리합니다. Computer Engineering Pack / Pattern / Method의 기본 참조 목록 367개에 보유한 자료를 더할 수도 있습니다.

## 사용하는 방식에 맞춰 고르세요

| 하고 싶은 일 | 선택 |
| --- | --- |
| 화면에서 작업을 따라가고 파일과 결과 확인하기 | **Workbench 1.9.26** |
| 터미널 명령·호스트 훅·MCP로 사용하기 | **Harness 1.8.25** |
| 직접 만든 도구 연결하기 | **SDK 0.2.11** |

Workbench와 Harness는 같은 코어를 사용합니다. CALF 데이터 폴더를 같게 지정하면 같은 작업을 볼 수 있습니다. 업데이트할 때는 이 폴더와 이전 작업의 런타임을 유지하세요.

[다운로드](DOWNLOADS.md) · [업데이트 내용](RELEASE-NOTES.md) · [이전 버전](LEGACY.md)

## 더 알아보기

[첫 작업](FIRST_TASK_KR.md) · [AI 연결](HOST_CONNECTIONS_KR.md) · [Repository Intelligence](REPOSITORY_BUILTIN_KR.md) · [개발 자료](ENGINEERING_KNOWLEDGE_KR.md) · [저장된 파일](ARTIFACT_LIFECYCLE_KR.md) · [로컬 MCP 도구](MCP_TOOL_EVALUATION_KR.md) · [SDK](SDK_README_KR.md)

로컬 모델 연결은 미리보기 기능입니다. 사용하려면 먼저 [Ollama·MLX 안내](LOCAL_MODELS_KR.md)를 확인하세요.

CALF만으로도 사용할 수 있습니다. 영상 작업을 관리할 때는 선택형 [FFmpeg 확장](https://github.com/VibePakcr/CALF-Extensions)을 추가할 수 있습니다. [CALF Connect](https://github.com/VibePakcr/CALF-Extensions/blob/main/ide-connect/INSTALL_KR.md)는 VS Code·Cursor·PyCharm·Antigravity IDE에서 Workbench를 여는 개발 프리뷰입니다.

## 사용 조건

CALF는 무료로 사용할 수 있습니다. 코어 소스는 공개하지 않으며 오픈소스 사용권을 부여하는 제품이 아닙니다. 무단 개변조·리버스 엔지니어링·재배포는 적용되는 약관과 법률에 따라 법적 제재를 받을 수 있습니다. 확장에는 별도로 제공하는 SDK·Adapter·MCP 인터페이스를 사용하며, 각 확장 자료의 라이선스를 따릅니다. 자세한 조건은 패키지에 포함된 라이선스 문서를 확인하세요. 연결한 AI 서비스의 요금과 이용 조건은 별도입니다.

## CALF

> **상태 안내**: 기존 `calf.vibepackr.com` 도메인은 종료되었으며, 현재 데스크톱 IDE 및 3-Tier 서명 SDK 개발은 [`VibePakcr/CALF_CodeWorks`](https://github.com/VibePakcr/CALF_CodeWorks)([제품 쇼케이스](https://lab.vibepackr.com/codeworks/) · [VibePackr 플랫폼](https://www.vibepackr.com/))에서 이어집니다. 기존 `v1.9.26` Workbench 및 `v1.8.25` Harness 릴리스 바이너리는 [GitHub Releases](https://github.com/VibePakcr/CALF/releases)에서 계속 내려받을 수 있습니다. 구조

![CALF 구조 — 한국어](calf-overview-kr-20261111.png)

![CALF architecture — English](calf-overview-en-20261111.png)
