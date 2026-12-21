# Update CALF Harness · Harness 업데이트

[Downloads](DOWNLOADS.md) · [Manual](MANUAL.md) · [Host connections](HOST_CONNECTIONS.md)

## English

1. Download the current Harness archive and `SHA256SUMS` from [GitHub Releases](https://github.com/VibePackr/CALF/releases/latest) and verify SHA-256 before extracting.
2. Extract into a **new directory** (use `tar -xzf` on Linux to preserve executable permissions).
3. Run `calf task home` in your existing environment to locate `CALF_WORK_HOME`. Preserve that records home, contracts, settings, and earlier `versions/` binaries pinned by existing tasks.
4. Run `./calf install` (or `.\calf.exe install`) from the new folder.
5. If you use a global `PATH` symlink, update it manually to the new physical `binary` path returned by `install`.
6. Refresh `helper` inside saved connection profiles by running `calf task connect use <kind> --verify` (or re-running `calf task connect <kind>`).
7. **Codex manual step**: open Codex, run `/hooks`, approve the updated hook commands, and start a **new Codex session**.
8. Verify with `calf --version`, `calf task connect status`, and `calf doctor /absolute/workspace`.

To roll back a managed update selection, use `calf update status` and `calf update rollback`, or point your symlink back to the retained binary in `versions/`.

## 한국어

1. [GitHub Releases](https://github.com/VibePackr/CALF/releases/latest)에서 최신 Harness 압축 파일과 `SHA256SUMS`를 내려받고 압축 해제 전에 SHA-256을 확인합니다.
2. **새 폴더**에 압축을 풉니다(Linux는 실행 권한 유지를 위해 `tar -xzf` 사용).
3. 기존 환경에서 `calf task home`을 실행해 `CALF_WORK_HOME` 경로를 확인합니다. 기록 폴더, 계약, 설정, 이전 작업이 참조하는 `versions/` 실행 파일은 삭제하지 않고 유지합니다.
4. 새 폴더에서 `./calf install`(또는 `.\calf.exe install`)을 실행합니다.
5. 전역 `PATH` 심볼릭링크를 사용하는 경우 `install` 출력의 `binary` 물리 경로로 직접 갱신합니다.
6. 저장된 연결 프로필의 `helper`가 새 버전을 가리키도록 `calf task connect use <kind> --verify`(또는 `calf task connect <kind>`)를 실행합니다.
7. **Codex 수동 단계**: Codex 내부에서 `/hooks`를 실행해 변경된 훅 명령을 승인하고 **새 Codex 세션**을 시작합니다.
8. `calf --version`, `calf task connect status`, `calf doctor /absolute/workspace`로 최종 상태를 확인합니다.

선택한 관리형 업데이트를 되돌릴 때는 `calf update status`, `calf update rollback`을 사용하거나, `PATH` 심볼릭링크를 보관된 이전 `versions/` 실행 파일로 되돌립니다.
