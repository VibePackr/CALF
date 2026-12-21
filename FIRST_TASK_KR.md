# Harness에서 첫 작업 시작하기

[설치](INSTALL_KR.md) · [매뉴얼](MANUAL.md) · [English](FIRST_TASK.md)

1. [호스트 연결 안내](HOST_CONNECTIONS_KR.md)에 따라 에이전트를 연결하고 테스트가 동작하는 작은 프로젝트에서 새 세션을 시작합니다. Codex는 `/hooks`로 훅 명령을 먼저 승인합니다.
2. 에이전트에 작은 작업을 맡깁니다. 원하는 결과와 변경 범위, 실행할 프로젝트 검사를 함께 지정합니다.
3. 변경 내용과 기록된 검증 결과를 확인합니다. 다른 도구에서 기록을 조회하려면 [작업 프로토콜](WORK_PROTOCOL_KR.md) 또는 [SDK 작업 예제](sdk/examples/tasks.py)를 참고합니다.

터미널에서 직접 작업을 실행하려면 지원 프로바이더(`antigravity`, `codex`, `local`, `openai`) 중 하나를 연결하고 `calf doctor`로 점검한 뒤 작업을 실행합니다.

```sh
./calf task connect antigravity   # 또는 codex, local ..., openai ...
./calf doctor /absolute/project
./calf task run /absolute/project "Fix the invoice rounding bug and run the project tests"
./calf task list
```

OpenAI API 키는 명령행 인자 대신 `calf ai-key` 표준 입력 JSON으로 OS Keychain에 저장합니다([MANUAL.md](MANUAL.md) 참고). Windows PowerShell에서는 `./calf` 대신 `.\calf.exe`를 사용합니다.
