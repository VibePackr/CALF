# CALF 호스트 연결

[English](HOST_CONNECTIONS.md) · [네이티브 호스트 키트](hosts/README_KR.md) · [매뉴얼](MANUAL.md)

CALF는 Codex, Antigravity, 로컬 Claude Code에서 작업하는 에이전트 하나를 감독합니다. 호스트의 계정·모델·승인 규칙·설정은 그대로 유지합니다. 현재 어댑터는 공통 Rust 코어를 사용하며, 별도 에이전트·로컬 모델·상주 서비스를 요구하지 않습니다. Claude 일반 채팅·Cowork·클라우드 Code 세션은 별도 모드입니다.

**설치할 코어 패키지와 함께 제공된 호스트 키트**를 사용합니다. 네이티브 Rust Claude Code 연결(`calf host prepare`, `inspect`, `apply`, `recover`, Python 불필요)은 [hosts/README_KR.md](hosts/README_KR.md)를 따르세요. 이전 키트에는 Python 어댑터가 있을 수 있습니다. 원래 버전과 함께 보관하고 새 코어에 과거 명령을 섞어 쓰지 않습니다.

기존 관리형 설치가 있다면 먼저 연결을 확인합니다. 같은 설치 루트와 보관된 실행 파일·상태를 유지하고 검토한 CALF 훅 정의만 적용합니다.

- **Codex (수동 검토 필수)**: `calf install`은 백업 후 `~/.codex/hooks.json`을 갱신하며 Codex 신뢰 설정은 변경하지 않습니다. 설치·업그레이드 때마다 Codex 내부에서 `/hooks`를 실행해 변경된 훅 명령을 승인하고 **새 Codex 세션**을 시작해야 합니다.
- **Antigravity**: `calf install`은 `~/.gemini/config/hooks.json`의 `calf-native` 항목만 갱신하며 무관한 훅은 보존합니다. 새 세션에서 `CALF Rust local history` 주입 여부를 확인합니다.
- **PDD 증명 게이트 경계**: 기본 `calf-native` 훅은 `Stop` 시점에 `proof_gate_validate.py`를 자동 호출하지 않습니다. `calf check-discover` / `calf check-profile` 또는 `proof_gate_validate.py`를 수동 실행하거나 [MANUAL.md](MANUAL.md)의 선택형 `intent-guard.mjs` Stop 훅을 사용합니다.

연결 설정·프로토콜 시험·코어 검사·실제 AI 세션은 서로 다른 근거입니다. 해당 릴리스의 검증 보고서에서 OS와 호스트 모드를 확인하세요. Windows·Linux 코어를 검증했다고 그 OS의 모든 호스트 앱까지 검증한 것은 아닙니다.

도구 프로세스가 정상 종료됐다는 사실만으로 작업을 완료 처리하지 않습니다. 등록 검사는 현재 파일과 실행 문맥에 일치해야 합니다. 호스트가 명령을 거부하면 그 기록을 보존하고 정상 승인 절차를 사용합니다. 검사를 약하게 바꾸거나 일괄 허용 규칙을 추가하거나 과거 PASS를 현재 판정으로 사용하지 않습니다.

AI 작업 전에 로컬 참조 자료를 확인하세요. 선택된 참조는 작업 입력으로 연결된 프로바이더에 전달될 수 있습니다. 지식·Repository MCP의 읽기 전용 조회 자체는 AI를 호출하지 않습니다.
