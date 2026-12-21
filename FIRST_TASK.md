# Your first Harness task

[Install](INSTALL.md) · [Manual](MANUAL.md) · [한국어](FIRST_TASK_KR.md)

1. Connect your agent through the [host connection guide](HOST_CONNECTIONS.md) and start a new session in a small project with working tests. For Codex, run `/hooks` first to approve the hook commands.
2. Give the agent a small task. State the expected result, the scope of changes, and the project check it should run.
3. Review the changes and recorded verification results. Use the [work protocol](WORK_PROTOCOL.md) or the [SDK task example](sdk/examples/tasks.py) to query task records from another tool.

For a terminal-only task run, connect one of the supported providers (`antigravity`, `codex`, `local`, `openai`), diagnose the workspace with `calf doctor`, and run the task:

```sh
./calf task connect antigravity   # or: codex, local ..., openai ...
./calf doctor /absolute/project
./calf task run /absolute/project "Fix the invoice rounding bug and run the project tests"
./calf task list
```

For OpenAI API connections, store the API key in the OS Keychain via `calf ai-key` stdin JSON rather than argv; see [MANUAL.md](MANUAL.md). On Windows PowerShell, use `.\calf.exe` in place of `./calf`.
