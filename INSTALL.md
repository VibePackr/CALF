# Install CALF Harness 1.8.28

[Downloads](DOWNLOADS.md) · [Manual](MANUAL.md) · [한국어](INSTALL_KR.md)

1. Download the Harness **1.8.28** archive for your OS and `SHA256SUMS` from [GitHub Releases](https://github.com/VibePackr/CALF/releases/tag/v1.8.28). Verify the archive digest before extracting:
   - macOS: `shasum -a 256 -c SHA256SUMS`
   - Linux: `sha256sum -c SHA256SUMS`
   - Windows PowerShell: `Get-FileHash .\CALF-Harness-1.8.28-windows-x86_64.zip -Algorithm SHA256`
2. Extract the **entire archive into a new directory**. On Linux, use `tar -xzf` to keep executable permissions.
3. Verify the executable from the extracted directory:
   - macOS / Linux: `./calf --version` and `./calf --help`
   - Windows PowerShell: `.\calf.exe --version` and `.\calf.exe --help`
4. Run `./calf install` (or `.\calf.exe install`). If you use a global `calf` symlink on `PATH`, point it to the versioned physical `binary` path returned by `install`.
5. Connect an AI provider (`calf task connect <antigravity|codex|local|openai>`) and run `calf doctor /absolute/project`.
6. **Manual host step for Codex**: open Codex, run `/hooks`, review and approve the updated hook commands, and start a **new Codex session**. CALF never alters Codex trust settings.
7. Follow [First task](FIRST_TASK.md) to run a task, or [MANUAL.md](MANUAL.md) for OS Keychain keys, Claude Code native setup, and optional PDD proof gate commands.

If you already use CALF, run `calf task home` first and keep `CALF_WORK_HOME`, contracts, settings, and prior `versions/` binaries referenced by existing tasks. See [UPDATE.md](UPDATE.md).

CALF is free to use. Connected AI services retain their own accounts, fees, and approval rules.
