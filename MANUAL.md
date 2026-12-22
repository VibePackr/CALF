# CALF Harness 1.8.29 Manual · 사용 안내

This manual documents CALF Harness **1.8.29** and the manual steps required after installation, upgrades, host hook updates, provider switching, and optional formal proof checks.

이 매뉴얼은 CALF Harness **1.8.29**의 설치·업그레이드·호스트 훅 갱신·AI 연결 전환·선택적 정형 검증(PDD) 시 사용자가 직접 수행해야 하는 수동 절차를 정리합니다.

## Guides · 안내 문서

| Topic | English | 한국어 |
| --- | --- | --- |
| Downloads | [DOWNLOADS.md](DOWNLOADS.md) | [DOWNLOADS.md](DOWNLOADS.md) |
| Install | [INSTALL.md](INSTALL.md) | [INSTALL_KR.md](INSTALL_KR.md) |
| Host connections | [HOST_CONNECTIONS.md](HOST_CONNECTIONS.md) · [hosts/README.md](hosts/README.md) | [HOST_CONNECTIONS_KR.md](HOST_CONNECTIONS_KR.md) · [hosts/README_KR.md](hosts/README_KR.md) |
| First task | [FIRST_TASK.md](FIRST_TASK.md) | [FIRST_TASK_KR.md](FIRST_TASK_KR.md) |
| Update and rollback | [UPDATE.md](UPDATE.md) | [UPDATE.md](UPDATE.md) |
| Work protocol | [WORK_PROTOCOL.md](WORK_PROTOCOL.md) | [WORK_PROTOCOL_KR.md](WORK_PROTOCOL_KR.md) |
| Local MCP | [MCP_TOOL_EVALUATION.md](MCP_TOOL_EVALUATION.md) | [MCP_TOOL_EVALUATION_KR.md](MCP_TOOL_EVALUATION_KR.md) |
| SDK | [SDK_README.md](SDK_README.md) | [SDK_README_KR.md](SDK_README_KR.md) |
| Current release | [CURRENT_RELEASE.md](CURRENT_RELEASE.md) | [CURRENT_RELEASE_KR.md](CURRENT_RELEASE_KR.md) |
| Earlier releases | [LEGACY.md](LEGACY.md) | [LEGACY.md](LEGACY.md) |

---

## 1. Post-Install and Upgrade Manual Steps · 설치·업그레이드 후 수동 절차

### 1.1 Verify SHA-256 Before Extraction · 압축 해제 전 SHA-256 검증

Download the platform archive and `SHA256SUMS` from [GitHub Releases](https://github.com/VibePackr/CALF/releases/tag/v1.8.29). Compare digests before extracting.

```sh
# macOS
shasum -a 256 -c SHA256SUMS

# Linux
sha256sum -c SHA256SUMS
```

```powershell
# Windows PowerShell
Get-FileHash .\CALF-Harness-1.8.29-windows-x86_64.zip -Algorithm SHA256
Get-Content .\SHA256SUMS
```

### 1.2 Extract into a New Folder and Preserve Retained Data · 새 폴더 압축 해제 및 기존 데이터 보존

- Extract the archive into a **new directory**. On Linux, use `tar -xzf CALF-Harness-1.8.29-linux-x86_64.tar.gz` to preserve executable permissions.
- Check the existing records home with `calf task home`. Keep `CALF_WORK_HOME`, existing contracts, settings, and prior `versions/` binaries referenced by earlier tasks.

- 압축 파일은 **새 폴더**에 풉니다. Linux에서는 실행 권한을 유지하도록 `tar -xzf`를 사용합니다.
- 기존 설치가 있으면 `calf task home`으로 기록 경로를 확인하고, `CALF_WORK_HOME`, 계약, 설정, 이전 작업이 참조하는 `versions/` 실행 파일을 삭제하지 않고 유지합니다.

### 1.3 Run `calf install` and Update PATH Symlink · 설치 실행 및 PATH 심볼릭링크 갱신

From the extracted folder, run the installer to stage the versioned physical binary and update host hook definitions:

```sh
# macOS / Linux
./calf install
```

```powershell
# Windows PowerShell
.\calf.exe install
```

If you invoke `calf` globally from `PATH`, update the symlink manually to the physical versioned path printed in the JSON `binary` field:

```sh
# macOS example (replace <sha> with the 12-char prefix returned by calf install)
ln -sfn "$HOME/Library/Application Support/CALF/versions/1.8.29-<sha>/calf" "$HOME/.local/bin/calf"
```

Linux와 macOS에서 전역 `calf` 명령을 쓰는 경우, `calf install` JSON 출력의 `binary` 경로로 심볼릭링크를 직접 갱신합니다.

### 1.4 Refresh Saved Connection `helper` After Upgrades · 업그레이드 후 저장 프로필 `helper` 갱신

Upgrading the binary does not rewrite `helper` inside previously saved connection profiles if the older binary still exists on disk. Re-run `calf task connect <kind>` or `calf task connect use <kind> --verify` with the new `calf` binary so `helper` points to the current versioned physical executable:

```sh
calf task connect antigravity
# or switch and verify an existing saved profile
calf task connect use antigravity --verify
```

업그레이드 뒤 기존 버전 바이너리가 디스크에 남아 있으면 저장된 프로필의 `helper`가 구버전을 가리킬 수 있습니다. 새 `calf` 실행 파일로 `calf task connect <kind>` 또는 `calf task connect use <kind> --verify`를 실행해 `helper` 경로와 프로바이더 상태를 갱신합니다.

---

## 2. Codex `/hooks` Manual Trust Review · Codex `/hooks` 수동 신뢰 검토

`calf install` updates `~/.codex/hooks.json` with the new versioned physical `calf` binary path and backs up the previous file. CALF does not modify Codex trust or approval settings.

`calf install`은 기존 `~/.codex/hooks.json`을 백업한 뒤 버전별 물리 `calf` 경로로 훅 정의를 갱신합니다. CALF는 Codex의 신뢰·승인 설정을 변경하지 않습니다.

Required manual steps after **every** install or version upgrade:

1. Launch Codex.
2. Run `/hooks` inside Codex.
3. Inspect the updated `calf` hook commands (`SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `Stop`, `Interrupt`) and approve them manually.
4. Start a **new Codex session** so the approved hooks take effect.

설치·버전 업그레이드 때마다 직접 수행할 순서:

1. Codex를 실행합니다.
2. Codex 내부에서 `/hooks`를 입력합니다.
3. 갱신된 `calf` 훅 명령(`SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `Stop`, `Interrupt`)을 검토하고 수동 승인합니다.
4. **새 Codex 세션**을 시작해 승인된 훅 적용 여부를 확인합니다.

---

## 3. Antigravity and Claude Code Host Setup · Antigravity·Claude Code 호스트 연결

### 3.1 Antigravity

`calf install` updates only the `calf-native` entries in `~/.gemini/config/hooks.json` and preserves unrelated hooks. Start a new Antigravity session and confirm that the `CALF Rust local history` PreInvocation notice appears.

`calf install`은 `~/.gemini/config/hooks.json`의 `calf-native` 항목만 갱신하며 다른 훅은 유지합니다. 새 Antigravity 세션을 시작해 `CALF Rust local history` 안내가 주입되는지 확인합니다.

### 3.2 Claude Code (Native Rust Core, No Python Required)

Use physical absolute paths. Ordinary Claude chat, Cowork, and cloud sessions are separate modes. For full details see [hosts/README.md](hosts/README.md) and [hosts/README_KR.md](hosts/README_KR.md).

```sh
/absolute/calf install --root /absolute/native-calf --no-hooks
/absolute/calf host prepare --root /absolute/claude-kit --revision 1.8.29-hosts.1 --core /absolute/calf --config /absolute/native-calf/config.json
/absolute/calf host inspect --settings /absolute/claude/settings.json
/absolute/calf host apply --root /absolute/claude-kit --revision 1.8.29-hosts.1 --settings /absolute/claude/settings.json --expected-sha256 HASH_FROM_INSPECT
```

After updating the connection, restart the Claude Code session. If `apply` is interrupted, inspect it without modifying settings:

```sh
/absolute/calf host recover --root /absolute/claude-kit
# Only after confirming the before/after state:
/absolute/calf host recover --root /absolute/claude-kit --acknowledge OPERATION_ID
```

Claude Code 연결 후에는 반드시 새 세션을 시작합니다. 적용 도중 중단된 경우 `calf host recover --root STORE`로 상태를 먼저 조회하고, 변경 전후가 확인된 경우에만 `--acknowledge OPERATION_ID`를 지정합니다.

---

## 4. Multi-Provider Connection, Switching, and OS Keychain · 다중 AI 연결·전환 및 키 보관

### 4.1 Inspect Saved Profiles and Active Selection · 상태 조회 (읽기 전용)

```sh
calf task connect status
calf task connect list
```

### 4.2 Configure Providers · 프로바이더별 연결 설정

```sh
# Antigravity (pins resolved agy binary SHA-256 up to 512 MiB)
calf task connect antigravity [EXECUTABLE] [--model MODEL]

# Codex (verifies `codex login status` and model name)
calf task connect codex [EXECUTABLE] [--model MODEL]

# Local loopback inference only (127.0.0.1, localhost, [::1])
calf task connect local <ollama|openai-chat> <ENDPOINT> <MODEL> [OUTPUT_TOKENS] [--no-probe]

# OpenAI API model (API key is stored separately in the OS Keychain)
calf task connect openai <MODEL> [ACCOUNT] [--no-probe]
```

To store an OpenAI API key in the OS Keychain without passing it in CLI arguments, pipe JSON via stdin to `calf ai-key`:

```sh
printf '{"account":"default","key":"YOUR_API_KEY"}' | calf ai-key
```

OpenAI API 키는 명령행 인자로 전달하지 말고 `calf ai-key` 표준 입력(stdin JSON)을 통해 OS Keychain에 저장합니다.

### 4.3 Switch Between Saved Profiles · 저장된 프로필 전환

```sh
calf task connect use <codex|antigravity|local|openai> [--verify]
```

Switching checks `config["kind"]`, validates absolute non-symlink regular `helper` paths, repairs stale or missing `helper` paths to the current physical `calf` binary, and with `--verify` probes the provider.

전환 시 `config["kind"]` 일치 여부와 `helper`의 절대경로·비심볼릭링크·일반 파일 여부를 검사하며, 누락되거나 구버전인 `helper`를 현재 물리 `calf` 경로로 보정합니다. `--verify` 옵션을 주면 연결 검증을 함께 수행합니다.

### 4.4 Local Diagnosis · 로컬 진단 (AI 호출 없음)

```sh
calf doctor /absolute/workspace
```

`calf doctor` checks records readability, connection configuration (`state: "configured"`), and discovered check tools without contacting the AI provider.

`calf doctor`는 AI를 호출하지 않고 기록 폴더, 연결 구성(`configured`), 검사 도구 존재 여부를 점검합니다.

### 4.5 Optional Advice-Only Advisor · 선택형 자문 전용 Advisor 연결

```sh
calf task connect advisor status
calf task connect advisor set <codex|antigravity|local|openai> [--mode on_stall|on_failure|review_only|on_stall_and_review] [--max-calls N] [--verify]
calf task connect advisor clear
```

`advisor` records read-only `advisor_advice` (`authority: false`, no file edits or completion verdicts) and optionally separates `review` from the executor provider (`review_only` / `on_stall_and_review`). Saved jobs pin `advisor-connection.json` via `advisorConnectionHash`.

`advisor`는 파일 편집이나 완료 판정 권한이 없는 `advisor_advice`(`authority: false`)만 기록하며, `review_only`·`on_stall_and_review` 모드에서는 `review` 단계를 실행기와 분리합니다. 제출된 작업은 `advisor-connection.json`의 해시를 `advisorConnectionHash`로 고정합니다.

### 4.6 ReFold Journal Inspection · ReFold 저널 압축·복원 조회

```sh
calf task refold TASK_ID [--unfold SEQ:HASH ...]
```

Inspect folded prior-attempt memos (`plannedPaths`, redacted `checks` summaries, `review`, `adviceRef`, `memoDigest`) read-only, and optionally unfold exact `(seq, hash)` references for allowed kinds (`check`, `baseline_check`, `attempt_result`, `advisor_advice`). Mismatched hashes, cross-task references, and disallowed kinds fail closed.

이전 시도의 압축 메모를 읽기 전용으로 조회하고, 허용된 기록 종류(`check`, `baseline_check`, `attempt_result`, `advisor_advice`)의 정확한 `(seq, hash)` 참조 원문을 마스킹·경계 크기로 복원합니다. 해시 불일치·타 태스크·비허용 종류는 fail-closed로 거부합니다.

---

## 5. PDD Proof Gate (`z3-smt` / Kani) Manual Execution and Optional Hook · PDD 증명 게이트 수동 실행 및 선택적 훅 연동

### 5.1 Runtime Wiring Boundary · 런타임 자동 호출 경계

Standard `calf-native` hooks registered by `calf install` do **not** automatically invoke `proof_gate_validate.py` on `Stop`. Formal checks run either through explicit CLI commands or via the optional `intent-guard.mjs` Stop hook in source checkouts.

`calf install`이 등록하는 기본 `calf-native` 훅은 `Stop` 시점에 `proof_gate_validate.py`를 자동 호출하지 않습니다. 정형 검증은 아래 CLI로 수동 실행하거나, 소스 저장소에서 선택형 `intent-guard.mjs` Stop 훅을 연동해 실행합니다.

### 5.2 Opt-in Native `z3-smt` Profile · 네이티브 `z3-smt` 프로필 실행

With external `z3` installed in any workspace:

```sh
# Discover proof profiles only, or combined with project tests
calf check-discover /absolute/workspace --proofs-only
calf check-discover /absolute/workspace --with-proofs

# Submit or run a task with opt-in z3-smt proof discovery (fails closed with no_proof_targets if proofs/*.smt2 is absent)
calf task submit --with-proofs /absolute/workspace "Verify and update the module"
calf task run --with-proofs /absolute/workspace "Verify and update the module"

# Execute a pinned check profile JSON (exit 0: SATISFIED, 1: VIOLATED, 2: UNKNOWN)
calf check-profile '{"workspace":"/absolute/workspace", ...}'
```

`z3` is pinned by `path`, `resolvedPath`, `sha256`, and `z3Version`. Missing or altered solver binaries fail closed.

외부 `z3`는 `path`, `resolvedPath`, `sha256`, `z3Version`으로 고정되며, 누락되거나 변경되면 fail-closed로 거부합니다.

### 5.3 Selective PDD Gate CLI (Source Repository) · 선택적 PDD 게이트 CLI

Install `z3` and optionally `kani` (Rust MIR verifier), then run from the Harness source repository:

```sh
# Diff-scoped check (--kani auto runs Kani when available and kernel changed)
python3 native/ops/proof_gate_validate.py --repo /absolute/repo --diff --kani auto --format json

# Full check (Z3 invariants + SANITY + mutants + 17 source anchors + 8 fileHashes + 11 Kani harnesses)
python3 native/ops/proof_gate_validate.py --repo /absolute/repo --all --kani required --format json
```

Optional `intent-guard.mjs` Stop hook mode is controlled via `INTENT_GUARD_PROOF_GATE`:

- `auto` (default): run formal checks when high-risk modules or proof specs change.
- `warn`: report failures without blocking the turn.
- `block`: block when proof verification or required proofs fail.
- `off`: skip the proof gate.
- Any unknown value fails closed as `UNKNOWN`.

`calf.evidence-boundary.v1` separates `PROVED` (model assertions `unsat` and required Kani harnesses passed), `TESTED` (negative mutants, anchors, runtime tests), and `UNVERIFIED` (missing, errored, or skipped formal verification).

---

## 6. Post-Install Verification Checklist · 설치·업그레이드 직후 수동 검증 체크리스트

1. Confirm binary version: `calf --version` outputs `"version":"1.8.29"`.
2. Confirm active provider and `helper`: `calf task connect status` shows expected `selectedKind`, `helperExists: true`, and `helper` pointing to `1.8.29-<sha>`.
3. Confirm workspace readiness: `calf doctor /absolute/workspace` reports `"version":"1.8.29"`, `records: "ready"`, `connection: "configured"`, `prepared: true`.
4. Codex users: run `/hooks` inside Codex, approve updated hook definitions, and open a new Codex session.
5. Antigravity users: open a new session and confirm `CALF Rust local history` appears.
6. Formal verification users: run `calf check-discover <workspace> --proofs-only` or `proof_gate_validate.py` manually when high-risk modules or proof specs change.
