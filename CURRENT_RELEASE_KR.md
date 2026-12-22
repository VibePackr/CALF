# CALF Harness 1.8.29 · Workbench 1.9.26
<!-- calf:current-release:start -->
harness: 1.8.29
workbench: 1.9.26
sdk: 0.2.11
Release state: published
Release channels: GitHub / GitLab
<!-- calf:current-release:end -->

## Harness 1.8.29 — ReFold 저널 압축·복원, 자문 전용 advisor 및 태스크 `--with-proofs`

Harness에 외부 의존성 추가 없이 불변 저널 기반 `ReFold` 압축·복원(`native/src/refold.rs`)을 추가했습니다. `repair` 단계에서 이전 시도를 시도별 메모(`plannedPaths`, 정확한 `(seq, hash)` 포인터가 포함된 마스킹 `checks` 요약, `review`, `adviceRef`, `memoDigest`, 최대 8회·16 KiB)로 접어 전달합니다. 허용된 기록 종류(`check`, `baseline_check`, `attempt_result`, `advisor_advice`)의 정확한 `(seq, hash)` 참조는 `calf task refold TASK_ID [--unfold SEQ:HASH ...]` 또는 API `op: "refold"`로 읽기 전용 복원할 수 있으며, 해시 불일치·타 태스크·비허용 종류는 fail-closed로 거부합니다.

선택형 자문 전용 `advisor` 연결(`calf task connect advisor [status|clear|set <codex|antigravity|local|openai> [--mode on_stall|on_failure|review_only|on_stall_and_review] [--max-calls N] [--verify]]`)은 편집 `actions`·완료 권한 없는 `advisor_advice`(`authority: false`)를 기록하고, 필요 시 `review` 모델을 실행기와 분리합니다. `advisor-connection.json`은 `job.json`의 `advisorConnectionHash`로 고정되어 `runtime()`, `worker()`, `light_edit`, `recheck`, `reconcile`에서 변조를 차단합니다. `calf task submit|run [--with-proofs] WORKSPACE REQUEST`는 프로젝트 검사와 함께 opt-in `z3-smt` 프로필 발견을 활성화하며, `proofs/*.smt2`가 없으면 `no_proof_targets`로 fail-closed 거부합니다. Workbench 1.9.26과 SDK 0.2.11은 변경하지 않았습니다.

## Harness 1.8.28 — PDD 증명 게이트 강화, 연결 검증 보완 및 Windows 이식성 수정

Harness `authority.rs`의 `DispatchGuards` 13개 필드에서 미검증 리터럴 `true` 대입을 제거하고 실제 검증 결과(`AdmissionWitness`, lease, lock-watch, confirmation)를 바인딩했습니다. `terminal_state_kind`가 `dispatched`를 필수로 요구하도록 정합화하고, `LockWatch::unchanged()` 실패를 `lease.revoked`에 전파하며 `.claimed`/`.terminal.json`에 `no_link` 검사를 추가했습니다. `check_profiles.rs`와 `proofs/run_proofs.py`는 SMT2 `(exit)`, 미허가 `(echo ...)`, `(check-sat)` 0건, 비어 있지 않은 `stderr`, 혼합 변이 결과를 fail-closed로 거부하며, 신규 `proofs/check_profiles_invariants.smt2`와 `SANITY:` 충족 가능성 검사를 실행합니다. `proofs/correspondence_manifest.json`은 `proof_kernel.rs`와 `.smt2` 7개 파일의 SHA-256 `fileHashes`를 고정하고 소스 앵커를 12개에서 17개로 확대했습니다. `proof_gate_validate.py`는 비신뢰 `<repo>/proofs/run_proofs.py` 실행 폴백을 제거하고 `requireCorrespondence`, `fileHashes`, `matched_proofs` 검증, `status`/`outcome` 동기화, `--diff`와 `--files` 병용을 적용했습니다.

`calf task connect`와 `calf doctor`는 `use` 시 `config["kind"]` 일치 여부, `codex`의 `ai::valid_model_name`, `openai`의 `ai::valid_account`, 절대 경로·비심볼릭링크·일반 파일 `helper` 여부를 검증하고, 단일 대시 플래그의 위치 인자 흡수를 차단했습니다. `status`/`list`는 읽기 전용 `work_home::locate()`를 사용하며, `api("connection")`에 `WriterLock`, `api("reconcile")`에 `WriteLease`를 적용했습니다. `reconcile.rs`는 Windows 경로 구분자를 정규화하고 중복·빈 `id`와 비불리언 `ok` 값을 거부합니다. Windows 이식성으로 `contract_parity.rs`의 `sha2::Sha256` 전환, `SAFE_CHILD_ENV`의 `TEMP`/`TMP`/`PATHEXT`/`WINDIR` 복원, `evidence.rs`와 `proof_gate_validate.py`의 `.exe` 우선 탐색을 적용했으며 `CURRENT_RELEASE*.md`에 `Release state: published` 메타데이터를 유지합니다. Workbench 1.9.26과 SDK 0.2.11은 변경하지 않았습니다.

## Harness 1.8.27 — 다중 AI 연결 CLI 전환과 doctor 판정 교정

Harness의 `calf task connect` 명령을 확장해 CLI에서 `codex`, `antigravity`, `local`, `openai` 프로필을 조회·설정·전환할 수 있습니다(`status`, `list`, `use <kind> [--verify]`, `codex [EXECUTABLE] [--model MODEL]`, `antigravity [EXECUTABLE] [--model MODEL]`, `local <ollama|openai-chat> <ENDPOINT> <MODEL> [OUTPUT_TOKENS] [--no-probe]`, `openai <MODEL> [ACCOUNT] [--no-probe]`). `use` 전환 시 누락되거나 변경된 `helper` 경로를 현재 물리 `calf` 실행 파일로 복구하며, `--verify` 옵션은 실제 연결 확인과 `antigravity` SHA-256 갱신을 수행합니다.

`calf doctor`는 공통 `connection_configured` 함수를 사용해 `ai_local::validate` 기준 유효한 루프백 `local` 연결을 `configured`로 판정하며, `antigravity` 실행 파일 해시 검사 상한을 128 MiB에서 512 MiB(`EXECUTABLE_LIMIT`)로 교정해 현재 `agy` 바이너리를 정상 검증합니다. API 키는 기존과 동일하게 OS Keychain(`calf ai-key`)에만 보관합니다. Workbench 1.9.26과 SDK 0.2.11은 변경하지 않았습니다.

## Harness 1.8.26 — opt-in Z3 SMT 검사 프로필과 Kani Rust MIR 커널

Harness에 opt-in `schema: 4` / `kind: "z3-smt"` 검사 프로필(`calf check-discover <workspace> --proofs-only` / `--with-proofs`, `calf check-profile`)을 추가했습니다. 외부 `z3`는 런타임 크레이트 의존성을 추가하지 않고 `path`, `resolvedPath`, `sha256`, `z3Version`을 고정하며, 미설치 또는 해시 변경 시 fail-closed로 거부합니다.

정규화된 검사 보고서와 `statusView.checks` 행에 `calf.evidence-boundary.v1` 분류(`PROVED`, `TESTED`, `UNVERIFIED` 및 `proved`/`tested`/`assumed`)를 포함합니다. 고위험 핵심 경로(`authority.rs`, `reconcile.rs`, `check_profiles.rs`)는 외부 의존성이 없는 `proof_kernel`을 직접 호출하며, Kani Rust MIR 하네스 11종(`CBMC 6.11.0`, `CaDiCaL 3.0.0`), Z3 SMT-LIB2 불변식 모델 및 음성 변이 4종, 소스 앵커 SHA-256 대응 바인딩 12종으로 검증합니다.

선택적 PDD 게이트(`proof_gate_validate.py`, `intent-guard.mjs`)는 고위험 모듈이나 정형 명세가 변경될 때만 정형 검증을 실행하며, UI·문서·패키징 변경은 기존 TDD/런타임 검사로 유지합니다. 기존 기록·계약·설정·작업별 고정 런타임을 보존합니다. Workbench 1.9.26과 SDK 0.2.11은 변경하지 않았습니다.

## Workbench 1.9.26 — 작업 공간 확보와 근거 그래프 조작

작업 관측 영역과 작업 기록 영역을 각각 스크롤합니다. Task Flow·Git Graph·Diff를 바꿔도 **Start a task**와 실행 기록에 필요한 공간을 유지합니다. 경계선을 끌어 비율을 조절하거나, 경계선에 초점을 두고 방향키를 사용하세요. Enter는 기본 비율로 되돌립니다.

**Evidence graph**에서 노드를 끌어 배치하고, 배경을 끌거나 스크롤하여 이동합니다. 확대·축소 버튼 또는 Ctrl/⌘ + 휠을 사용할 수 있습니다. **Fit to view**는 화면에 맞추고 **Reset layout**은 처음 배치로 복원합니다. 초점이 있는 노드는 Shift + 방향키로 이동할 수 있습니다. 화면을 위한 임시 조작이며 근거 기록·관계·완료 판정은 변경하지 않습니다.

Git Graph는 기존의 로컬 커밋·브랜치 보기입니다. 병합, 로컬 변경, 충돌, 분리된 HEAD, 로컬 추적 참조의 앞섬·뒤처짐을 표시하며 최근 커밋 최대 20개를 조회합니다. fetch나 저장소 변경은 수행하지 않습니다. 파일 의존 관계 그래프는 별도 보기이며 이번 변경에 포함하지 않습니다.

1.9.25의 Updates를 사용하거나 1.9.26을 새 폴더에 풀고 기존 기록 위치를 유지하세요. 이전 설치본과 롤백을 보존합니다. Harness 1.8.25와 SDK 0.2.11은 변경하지 않습니다. [업데이트 안내](UPDATE.md) · [온라인 매뉴얼](https://calf.vibepackr.com/manual/?lang=ko#workspace-graphs).



## Workbench 1.9.25 — 업데이트와 롤백을 간결하게

Updates에는 **실행 중인 버전**, **검증된 새 업데이트 후보 최대 하나**, **검증된 직전 롤백 버전**을 표시합니다. 이전 버전의 창이 계속 열려 있으면 선택된 버전과 구분해 알려줍니다. 업데이트 후보는 실행 중인 버전과 선택된 버전 모두보다 새로워야 합니다.

이전 설치본은 접힌 **Retained versions**에서 버전별로 묶어 조회합니다. 실행 버튼을 반복하지 않으며 파일은 그대로 보관합니다. 업데이트 후보나 직전 버전의 검증에 실패하면 해당 실행 기능을 비활성화하고 이유를 표시합니다. 실제 업데이트·롤백 때는 기존 네이티브 경로가 파일을 다시 검증합니다.

자동 다운로드나 자동 버전 전환은 없습니다. 기록·계약·설정·감사 이력·작업별 고정 런타임을 보존하며, 보관 목록 조회는 기존 로컬 항목 32개 한도를 유지합니다. Harness 1.8.25와 SDK 0.2.11은 변경하지 않습니다.

1.9.24의 Updates를 사용하거나 1.9.25를 새 폴더에 풀고 기존 기록 위치를 유지하세요. [업데이트 안내](UPDATE.md) · [온라인 매뉴얼](https://calf.vibepackr.com/manual/?lang=ko#update-view).



## Workbench 1.9.24 — 작업 흐름과 중단 이유 확인

**Flow**와 **History**에서 같은 최근 검증 기록을 흐름도와 시간순 목록으로 전환합니다. 작업 요청·기록된 상태·확인 가능한 상태 설명을 함께 보여줍니다. 단계를 선택하면 기록·작업 정보를 읽고, **Task evidence**에서 현재 검증 상태를 확인할 수 있습니다.

**Review requests**로 Attention을 열고 **Needs review**, **Observation gaps**, **All observed**로 같은 제한된 네이티브 조회 결과를 나눠 봅니다. 카드에는 과거 결과와 현재 완료 여부를 구분하고, 관측 시각과 근거 참조를 표시합니다. 작업을 열어 근거를 읽은 뒤 기존 검토 기능을 사용하세요.

기존 기록을 읽는 화면 개선입니다. 별도 실행 엔진·작업 DB·자동 승인·원격 승인·호스트 작업 제어를 추가하지 않습니다. 이전 기록과 작업별 고정 런타임을 보존하며 Harness 1.8.25와 SDK 0.2.11은 유지합니다.

Workbench 1.9.23의 Updates를 사용하거나 1.9.24를 새 폴더에 풀고 기존 기록 위치를 유지하세요. [화면 안내](WORK_STATE_VIEW_KR.md) · [온라인 매뉴얼](https://calf.vibepackr.com/manual/?lang=ko#work-state).

## Previous releases / 과거 릴리즈


## 1.8.25 / 1.9.23 — 과거 장애 평가·반증 검증·이벤트 재개

과거 장애의 정답·미래 자료를 분리하고 진단과 보고서를 별도 평가합니다. 가설·반례·대안을 실제 네이티브 CHECK에 결속하며, 명시적으로 등록한 이벤트로 지정 관리 작업만 재개합니다. 중복·만료 이벤트와 중단 후 불확실한 재실행을 차단합니다. 기존 기록·계약·설정과 작업별 고정 실행기를 보존합니다.

호스트 감사 로그가 새 기록으로 64MiB를 넘기 전에 자동 회전합니다. 이전 기록은 크기·SHA-256 영수증과 함께 콜드로그로 보관합니다. 작성자는 OS 잠금을 공유하며, 감사 저장에 실패한 이벤트는 처리 완료로 표시하지 않습니다.

CLI와 공통 API의 `calf evaluation`·`calf events`로 사용합니다. [사용법과 필드](WORKFLOW_HARDENING_KR.md) · [온라인 매뉴얼](https://calf.vibepackr.com/manual/?lang=ko#workflow-hardening). SDK 0.2.11은 유지합니다.

Workbench 1.9.22의 Updates를 사용하거나 1.9.23을 새 폴더에 푸세요. 기존 기록 폴더와 작업별 고정 실행기는 유지하며, 연결 작업은 원래 호스트에서 계속됩니다.

## Previous releases / 과거 릴리즈

# CALF Workbench 1.9.22

## Workbench 1.9.22 — 연결 작업 상태 조회

Connected tasks에서 카드를 누르면 해당 호스트 작업의 기록을 읽습니다. 작업 폴더를 선택하기 전에도 사용할 수 있습니다. Refresh status는 현재 선택한 같은 작업을 다시 조회합니다.

작업이 제한된 목록이나 갱신된 목록에서 빠져도 선택한 ID를 유지해 그 작업을 직접 조회합니다. 연결을 읽을 수 없으면 다른 작업의 결과를 대신 보여주지 않고 오류를 표시합니다. 기존 호스트 연결을 확인한 뒤 다시 조회하세요. 읽기 전용 조회를 위해 작업을 재시작할 필요는 없습니다.

Response ended는 호스트의 응답 종료 기록입니다. 프로세스의 실행 여부나 전체 작업의 완료를 입증하지 않습니다. 현재 완료 여부를 평가하지 않았으면 UNKNOWN을 유지합니다.

좌측 메뉴의 보조 패널은 중앙 작업 영역에 표시됩니다. Close 또는 Esc로 작업 화면에 돌아갑니다. 패널을 전환해도 저장하지 않은 환경설정 초안은 유지되며, Save preferences를 눌러야 저장됩니다.

Workbench 1.9.21의 Updates에서 확인하거나 1.9.22를 받아 새 폴더에 압축을 푸세요. 기존 기록 폴더·계약·환경설정과 작업별 고정 런타임을 유지합니다. 업데이트를 준비하는 동안 현재 창은 계속 실행되며 연결된 작업은 원래 호스트에서 계속됩니다.

## Previous releases

# CALF 이번 업데이트

Under Patch 2026-11-19 · Rust 읽기 전용 모델·스킬 선택 평가, 체크포인트에 결속한 Lane 실패·시간·사용량 계측과 미확인 비용 구분을 추가했습니다. 로컬 계획 응답의 nullable 해시 검사도 보완했습니다. Harness 1.8.24·Workbench 1.9.21·SDK 0.2.11과 기존 기록·계약·설정·작업 런타임을 유지합니다. [사용법과 실제 모델 비교](ROUTING_EVALUATION_KR.md)

연결 작업 상태: 대화 기록이 길어져도 원본 기록을 지우거나 연결 설정을 바꾸지 않고 최신 응답을 조회합니다.

Under Patch 2026-11-17 · Mac의 신뢰 브로커와 별도 Linux 호스트를 연결하는 선택형 Rust 작업 위임입니다. 고정 저장소 읽기 조회·정확한 티켓·로컬 확인·일회성 권한·최소 결과를 제공합니다. 기존 기록·계약·설정·진행 작업 런타임을 보존합니다. [사용 범위](CALF_mannual.html#operation-delegation)

Under Patch 2026-11-16 · 버전 번호 유지. 객체·공통/타입별 속성·관계의 도메인과 범위·제약 적용 시점을 [명세](ONTOLOGY_MODEL_KR.md)와 [JSON](ONTOLOGY_MODEL.json)으로 제공합니다. Rust 검증기와 필드 정의를 공유하며 모든 기록 추가 경로에서 철회 기록 재승격을 차단합니다. 기존 기록 형식·계약·설정·작업 런타임은 유지합니다.

Harness **1.8.24** · Workbench **1.9.21** · SDK **0.2.11** 유지.

작업 하나의 근거 그래프, 오래된 기록 검색·페이지 이동, 주변·역참조·경로 탐색과 직접·간접 영향 후보를 읽기 전용으로 확인합니다. 기존 기록·계약·설정과 작업 실행을 보존합니다. [사용법](ONTOLOGY_GUIDE_KR.md)

## Earlier updates / 이전 업데이트


명시적으로 연결한 Codex 작업을 Connected tasks 카드와 Task status에서 읽습니다. 같은 채팅의 최신 응답 기록을 자동 추적하며, 작업 실행·중단·재시작은 하지 않습니다. 기록 쓰기와 조회가 겹쳐도 확정 기록을 읽고 현재 검증이 진행 중이면 미확인으로 표시합니다.

과거 결과와 현재 검증을 구분합니다. 완료 기준이 등록되지 않은 작업의 UNKNOWN은 유지하며, 응답 종료를 전체 작업 완료로 표시하지 않습니다. 기존 기록·계약·설정·고정 런타임과 SDK 0.2.11은 보존합니다.

## Earlier updates / 이전 업데이트

# CALF 이번 업데이트



보조 화면을 중앙 작업 영역에 표시해 뒤쪽 버튼과 겹치지 않도록 정리했습니다. 닫기·키보드 이동·작은 창·빈 폴더와 업데이트 버튼의 동작도 다듬었습니다.

작업 상태는 선택한 폴더에 속한 보관 기록과 해당 작업의 원래 런타임을 읽습니다. 과거 결과와 현재 관측을 구분하고, 확인할 수 없는 정보는 그대로 표시합니다. 기존 기록·계약·설정과 작업 런타임은 유지합니다. SDK 0.2.11은 변경하지 않았습니다.

## Earlier updates / 이전 업데이트

# CALF 이번 업데이트



반복해서 남긴 수정 사항을 다음 요청에서 골라 넣을 수 있습니다. 추가·되돌리기는 초안만 바꾸며, 제목·닫기 버튼은 본문을 스크롤해도 위에 남습니다. [실제 화면과 사용법](REQUEST_GUIDANCE_KR.md).

기존 기록·계약·설정과 필수 검사는 유지합니다. SDK 0.2.11과 확장팩은 변경하지 않았습니다.

## Earlier updates / 이전 업데이트

# CALF 현재 패치



Harness **1.8.20** · Workbench **1.9.17** · SDK **0.2.11** 유지.

기본 지식은 설치 후 바로 사용하고, 개인 Markdown·텍스트 자료는 폴더 선택 한 번으로 검사·색인·연결합니다. 기존 참조 선택과 작업 기록·계약·설정은 보존합니다. [개발 자료 사용법](ENGINEERING_KNOWLEDGE_KR.md).

## Previous published release

# CALF — 개인 작업 흐름 개선



하네스 **1.8.19** · 워크벤치 **1.9.16** · SDK **0.2.11**(변경 없음)입니다.

취소·일시 정지 요청 뒤에도 미해결 작업을 표시하고, 런타임·검사 근거를 확인할 수 없으면 상태 불명으로 알립니다. 제한된 조회에서 거짓 정상 표시를 방지합니다. [주의 목록 변경](WORK_ATTENTION_HARDENING_KR.md). 별도 [CALF Connect](https://github.com/VibePackr/CALF-Extensions/tree/main/ide-connect)는 네 IDE에서 Workbench 실행과 읽기 전용 조회를 제공합니다. [실제 화면 매뉴얼](https://github.com/VibePackr/CALF-Extensions/blob/main/ide-connect/MANUAL_KR.md)에서 세 OS의 연결 과정을 확인하세요.

## 이전 배포: 공학 지식 참조


하네스 **1.8.18** · 워크벤치 **1.9.15** · SDK **0.2.11**입니다.

공유 Rust 코어에 필요한 공학 지식만 조회하는 기능, 로컬 전문 검색 인덱스, 작업별 참조 고정과 Workbench 지식 패널을 추가했습니다. 기본 제공하는 참조는 367개입니다. 검증에 사용한 비공개 문서 4,334건은 배포 파일에 포함하지 않습니다. [지식 조회 안내](ENGINEERING_KNOWLEDGE_KR.md) · [로컬 모델 연결과 한계](LOCAL_MODELS_KR.md).

Windows와 Debian에서 합성 제공자를 이용한 가져오기·재개·수정·독립 검사를 통과했습니다. Mac의 실제 Codex 작업도 등록 검사와 별도 검토를 통과했습니다. Qwen MLX·Ollama 시험은 기존 자원 가드가 중단해 작업 완료까지 검증되지는 않았습니다. CALF 자체에는 추가 모델이 필요하지 않습니다.

## 이전 공개 배포본


이 문서는 하네스 1.8.17 · 워크벤치 1.9.13 · SDK 0.2.10을 설명합니다. 공개 릴리즈와 현재 설치 버전은 별도로 확인해야 합니다. 배포본은 [최신 공개 릴리즈](https://github.com/VibePackr/CALF/releases/latest)에서 받으세요.

CALF는 독립적으로 무료로 사용할 수 있습니다. 연결한 AI 서비스의 계정·요금·승인 규칙은 그대로 적용됩니다. VibePackr 연동은 선택 사항이며, 조직 계정을 요구하거나 작업 이력을 자동 전송하지 않습니다.

## 첫 요청부터 결과 확인까지

다섯 단계 안내에서 작업 폴더 선택, AI 연결, 요청 작성, 검사 환경 확인, 결과 조회를 이어갑니다. 검사 항목을 찾았다는 표시가 검사를 실행하거나 통과했다는 뜻은 아닙니다. 기존 작업 계약과 완료 기준은 그대로 적용됩니다.

**Shape your request → My saved outlines**에서 요청 양식을 최대 8개까지 이 기기에 저장합니다. 필요할 때 목록을 불러오고, 비어 있는 도움말 입력란에만 적용합니다. 작성 중인 요청문은 유지됩니다. 내용을 검토한 뒤 요청문에 추가하세요. 저장과 목록 제거는 기존 개인 기록에 추가되며, 이전 기록과 작업 방식 설정은 보존됩니다. 새 작업은 새로 검수해야 합니다.

중단된 작업에는 근거 확인, AI 연결 점검, 보관된 런타임 확인, 실패한 검사 검토 등 다음 행동을 안내합니다. 안내만으로 재시도하거나 실행 권한을 부여하거나 완료 처리하지 않습니다.

## 작업 요약 내보내기

작업의 **Result summary → Export task summary**에서 JSON 내용을 확인하고 **Confirm local export**를 누릅니다. 파일을 로컬에 저장할 뿐 외부로 전송하지 않습니다. 소스 내용·파일 경로·설정·원본 증거 파일은 포함하지 않습니다. 요청문은 사용자가 선택할 때만 포함하며, 공유 전 민감한 내용이 없는지 확인해야 합니다.

요약에는 기록 체크포인트, 계약 지문, 최대 32개 기록 참조와 과거 결과가 들어갑니다. 현재 판정은 항상 `NOT_EVALUATED`입니다. 지문 검사는 문서의 일관성을 확인할 뿐 서명·출처 인증·현재 완료 증명이 아닙니다. 미리보기 뒤 기록이 바뀌면 다시 확인해야 하며, 이미 내보낸 파일은 덮어쓰지 않습니다.

SDK는 `release_info`, `request_templates`, `handoff`, `validate_handoff`를 제공합니다. `examples/task_handoff.py`는 로컬 미리보기 예제입니다. VibePackr 쪽 연동에서는 입력 검증과 별도로 자체 작업 계약·권한·원본 근거·현재 검사를 적용해야 합니다. 특정 VibePackr 접속 주소를 가정하지 않으며, 이 릴리즈만으로 기업 환경의 실제 가져오기까지 검증됐다고 주장하지 않습니다.

## 설치 전 확인

macOS ARM64는 macOS 14 이상이 필요하며, 최종 앱의 배포 서명과 공증을 별도로 확인해야 합니다. Windows x64는 WebView2가 필요하고 게시자 서명도 별도 배포 검사입니다. Linux x64는 GTK 3와 WebKitGTK 4.1이 필요하며 현재 검증 기준은 Debian 13입니다. 모든 운영체제 구성의 호환성을 보증하지는 않습니다.

이전 배포본·작업 런타임·기록·계약·설정은 보존합니다. 새 배포본을 올려도 다른 사용자의 앱과 호스트 훅이 자동으로 바뀌지는 않습니다.

Task Flow는 왼쪽에서 오른쪽으로 실행 순서를 보여주고, **Work / Checks / Repair / retry** 레인으로 단계 종류를 구분합니다. 레인 이름은 가로로 스크롤해도 보입니다. 위아래 위치는 성공·실패나 중요도를 뜻하지 않으며 노드 간격은 소요 시간에 비례하지 않습니다.


## Workbench 1.9.14: 모니터·좌측 패널 수정

민트색 사용량·숫자는 유지하고 남은 구간을 가는 트랙으로 정리했습니다. CPU의 전체 코어 수와 사용량 상위 3개를 구분하며, 좌측 패널은 맨 아래 메뉴와 버전 표시까지 따로 스크롤할 수 있습니다. 맥·윈도우·Debian에서 화면을 확인했습니다. 하네스 1.8.17·SDK 0.2.10과 기존 기록·계약·설정, 이전 배포본은 유지합니다. [자세히](MONITOR_UI_FIX_KR.md) · [English](MONITOR_UI_FIX.md).
