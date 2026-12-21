# CALF host connections

[한국어](HOST_CONNECTIONS_KR.md) · [Native host kit](hosts/README.md) · [Manual](MANUAL.md)

CALF supervises one agent working in Codex, Antigravity, or local Claude Code. Each host keeps its own account, model, approval rules, and settings. Current adapters use the shared Rust core; no extra agent, local model, or resident service is needed. Ordinary Claude chat, Cowork, and cloud Code sessions are separate modes.

Use the **host kit included with the exact core package**. Follow [hosts/README.md](hosts/README.md) for the native Rust Claude Code setup (`calf host prepare`, `inspect`, `apply`, `recover`; no Python required). Older kits may contain a Python adapter; keep them with their original version rather than mixing old adapter commands with a newer core.

Inspect an existing managed installation first. Keep the same root, retained binaries, and state. Apply only the reviewed CALF hook definitions.

- **Codex (manual review required)**: `calf install` updates `~/.codex/hooks.json` with a backup, without modifying Codex trust settings. After every install or upgrade, open Codex, run `/hooks`, approve the updated hook commands, and start a **new Codex session**.
- **Antigravity**: `calf install` updates `calf-native` entries in `~/.gemini/config/hooks.json` and preserves unrelated hooks. Start a new session to verify `CALF Rust local history`.
- **PDD proof gate boundary**: Standard `calf-native` hooks do not automatically invoke `proof_gate_validate.py` on `Stop`. Run `calf check-discover` / `calf check-profile` or `proof_gate_validate.py` manually, or wire the optional `intent-guard.mjs` Stop hook described in [MANUAL.md](MANUAL.md).

A configured route, protocol test, native-core test, and actual AI session are different evidence. Check the release verification report for the exact OS and host mode. Windows/Linux core qualification does not by itself qualify every host application on those systems.

A tool process exiting normally is not task completion. Registered checks must match the current files and execution context. If a host denies a command, retain the denial and use its ordinary approval flow. Do not weaken checks, add blanket allow rules, or treat historical PASS as a current verdict.

Inspect any local reference collection before running an AI task: selected references may be sent to the connected provider as task input. Read-only knowledge and Repository MCP queries themselves make no AI calls.
