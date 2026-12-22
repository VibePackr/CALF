# CALF Harness 1.8.29 설치

[다운로드](DOWNLOADS.md) · [매뉴얼](MANUAL.md) · [English](INSTALL.md)

1. [GitHub Releases](https://github.com/VibePackr/CALF/releases/tag/v1.8.29)에서 운영체제에 맞는 Harness **1.8.29** 압축 파일과 `SHA256SUMS`를 내려받고, 압축을 풀기 전에 SHA-256을 확인합니다.
   - macOS: `shasum -a 256 -c SHA256SUMS`
   - Linux: `sha256sum -c SHA256SUMS`
   - Windows PowerShell: `Get-FileHash .\CALF-Harness-1.8.29-windows-x86_64.zip -Algorithm SHA256`
2. **압축 파일 전체를 새 폴더에 풉니다.** Linux에서는 실행 권한 유지를 위해 `tar -xzf`를 사용합니다.
3. 압축을 푼 폴더에서 실행 파일을 확인합니다.
   - macOS / Linux: `./calf --version`, `./calf --help`
   - Windows PowerShell: `.\calf.exe --version`, `.\calf.exe --help`
4. `./calf install`(또는 `.\calf.exe install`)을 실행합니다. 전역 `PATH` 심볼릭링크를 사용하는 경우 `install` 출력의 `binary` 물리 경로로 심볼릭링크를 직접 갱신합니다.
5. AI 프로바이더를 연결(`calf task connect <antigravity|codex|local|openai>`)하고 `calf doctor /absolute/project`로 점검합니다.
6. **Codex 수동 승인 단계**: Codex 내부에서 `/hooks`를 실행해 갱신된 훅 명령을 직접 검토·승인하고, **새 Codex 세션**을 시작합니다. CALF는 Codex 신뢰 설정을 변경하지 않습니다.
7. [첫 작업 안내](FIRST_TASK_KR.md)를 따라 작업을 실행합니다. OS Keychain 키 보관, Claude Code 네이티브 연결, 선택형 PDD 증명 게이트 실행법은 [MANUAL.md](MANUAL.md)에 정리되어 있습니다.

기존 설치가 있으면 먼저 `calf task home`으로 기록 위치를 확인하고, `CALF_WORK_HOME`, 계약, 설정, 이전 작업이 참조하는 `versions/` 실행 파일을 유지합니다. 절차는 [UPDATE.md](UPDATE.md)를 참고합니다.

CALF는 무료로 사용할 수 있습니다. 연결한 AI 서비스의 계정·요금·승인 규칙은 해당 서비스 기준을 따릅니다.
