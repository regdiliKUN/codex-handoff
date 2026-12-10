[简体中文](README.md) | **English** | [日本語](README.ja.md)

# Codex Handoff

**Switch to another computer and pick up your last chat.**

A local handoff tool for Codex chats, for two **Windows x64** computers used in turn. It has a graphical interface, a prominent start button, automatic backups and file verification; the portable build runs with a double-click and needs no Python.

> **Note:** the interface is currently in **Chinese**.

[Download the Windows portable build](https://github.com/regdiliKUN/codex-handoff/releases/download/v1.2.0/codex-handoff-1.2.0-win-x64.zip) · [Release notes](https://github.com/regdiliKUN/codex-handoff/releases/tag/v1.2.0) · [Detailed guide (Chinese)](docs/使用说明.md)

> **v1.2.0**: building on 1.1.2, strengthens migration package validation (manifest fields, file counts and sizes, paths, links / junctions) and target folder cleanup; repeated exports with unchanged content reuse the latest snapshot directly; adds `--version`, `--self-test`, `--diagnose` and `--verify-store` command-line self-checks. All 108 bundled tests pass; acceptance of continuing the original chat on a second physical computer is not yet complete. This is a third-party helper, not an official OpenAI sync feature. The first time, back up first and do an A → B → A round trip.

## Three steps to start

1. **Choose a direction**: take chats from this computer / receive them on this computer.
2. **Choose a folder**: an existing cloud-sync folder, NAS or relay folder on a removable drive.
3. **Click the big button**: start exporting chats / start receiving chats.

The start button is fixed at the bottom of the window; progress, failure reasons and the next step after completion are shown right on the page. Project options and the log are collapsed by default.

```mermaid
flowchart LR
    A[Computer A: close Codex and export] --> B[Wait for the relay folder to finish transferring]
    B --> C[Computer B: back up first, then receive]
    C --> D[Open the original chat and keep working]
```

## What it can do

- Carries chat transcripts, archives, the session index, session databases of supported versions and some desktop project metadata.
- Optionally carries regular project folders, generated images and visualisation files in the package.
- Files with identical content reuse existing objects; later runs only add changed files and database snapshots — file-level incremental.
- Backs up automatically before receiving, and can restore the records from before the most recent operation.
- Checks running processes, SHA-256 hashes, database integrity and schema, path scope and the local handoff baseline.
- Keeps chat transcript bytes unchanged, adapting the Codex data folder and user folder prefixes in active metadata.

## First use

1. Install the same Codex version on both computers and sign in with the same account on each.
2. Download the ZIP, unzip it and double-click `CodexHandoff.exe`.
3. On A, fully quit Codex (including the tray background) and every Codex CLI, then export to the relay folder. Regular ChatGPT can keep running.
4. **Wait until all files have finished syncing or copying**, then on B quit Codex and receive.
5. On B, open an old chat and send a test message; then export from B and receive on A to confirm the round trip works.

Receiving replaces the chats and project files within the handoff scope with the snapshot and deletes files there that the snapshot doesn't have; local content goes into a backup first, and **it does not automatically merge new chats made separately on the two computers**. Please read [scope and recovery](docs/使用说明.md) (Chinese) first.

## Scope

| Item | Current support |
| --- | --- |
| Operating system | Windows x64; other systems not verified |
| Handoff mode | Two computers used in turn, handing off after closing the app |
| Databases | `state_5.sqlite`, `thread_history_1.sqlite`; a different schema stops the import |
| Project folders | Keep the same drive letters and paths where possible; no custom drive mapping |
| Git worktrees / submodules | Pointers and registrations are not migrated automatically |
| Account, config, plugins, skills, MCP, claude-mem | Configured separately on each computer, not migrated with chats |
| Transfer channel | Uses your existing cloud drive, NAS or removable drive; the program provides no online sync |

Migration data and backups contain chat transcripts and are not encrypted. Don't advance the same set of records on both computers at the same time; updates the cloud drive hasn't delivered yet can't be caught early by the local conflict check.

## Running from source and testing

Using Python 3.12+ on Windows (with Tkinter), run:

```powershell
py -3.12 handoff.py
py -3.12 -m unittest discover -s tests -p "test_*.py" -v
```

Tests only use isolated temporary folders and a mock UI engine and never touch your real chats. All 108 tests (79 engine, 25 UI, 4 build/verification) pass; see the [verification record](docs/验证记录.md) for full boundaries and the [iteration record](docs/迭代记录.md) for per-round changes (Chinese).

> The test temporary folders are created next to `tests/`. The program refuses project folders inside protected locations such as `%LOCALAPPDATA%`, `%APPDATA%` or the user's home folder, so put the repository outside them (e.g. `D:\src\codex-handoff`) before running the tests, otherwise about 8 tests fail with "the project folder can't be inside … system folder".

## Building the portable build

```powershell
.\build.ps1
```

The build script creates `.venv` in the project, installs a pinned PyInstaller, then calls `build_exe.py`: it writes version resources matching `handoff.VERSION` and the icon, runs the EXE self-test after packaging, and outputs `CodexHandoff.exe` in the repository root. Running from source needs no third-party Python libraries.

## Data locations

- Codex data folder: reads `CODEX_HOME` first, default is the current user's `.codex`.
- Tool settings, baseline and backups: `%LOCALAPPDATA%\CodexHandoff`.
- Relay folder: chosen by you in the UI; historical objects are not cleaned up automatically.

This repository and the release packages contain only the program and documentation — no user chats, login information or migration snapshots. When reporting problems, please remove chat transcripts, credentials and private paths first.

## License

AGPL-3.0, see [LICENSE](LICENSE).
