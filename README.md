<p align="center"><img src="docs/img/paddock-logo.svg" width="296" height="64" alt="Paddock"></p>

# Paddock

A desktop board for Windows that shows all your terminal AI agents (Claude Code, Codex, Gemini and others) on one screen.

[![Release](https://img.shields.io/github/v/release/vurix-research/paddock-windows?style=flat-square&label=release)](https://github.com/vurix-research/paddock-windows/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-black?style=flat-square)](LICENSE)

## Demo

![Paddock: six agents on one board; one needs you and a click opens its terminal](docs/img/demo.webp)

Every picture is the real app with sample data.

<table>
<tr>
<td width="50%" valign="top"><img src="docs/img/board.webp" alt="Board"><br><b>One board.</b> Each agent is a card with its name and state. Click to go to its window; Esc to come back.</td>
<td width="50%" valign="top"><img src="docs/img/states.webp" alt="States"><br><b>States.</b> Busy, needs you, done or stopped. Whatever needs attention stands out.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/img/talk.webp" alt="Order bar"><br><b>Order bar.</b> <code>@name</code> sends to one agent, <code>@team</code> to a whole group.</td>
<td width="50%" valign="top"><img src="docs/img/asks-before-deleting.webp" alt="Permissions"><br><b>Permissions.</b> When an agent asks before deleting something, answer from the board.</td>
</tr>
</table>

Also: teams, dictation, workspaces per project, notes, live previews and plan usage. Everything is in the [guide](docs/guide.md).

## Windows

This repository is the Windows build of Paddock. Download from the [latest release](https://github.com/vurix-research/paddock-windows/releases/latest):

| File | What it is |
|---|---|
| `paddock-terminal-dashboard-setup-x64.exe` | One-click installer: double-click and Paddock installs and opens (per user, no admin rights; adds Start menu and desktop shortcuts) |
| `paddock-terminal-dashboard-win-x64.zip` | Portable: unzip and run `Paddock-Terminal-Dashboard.exe` |

The builds are not code-signed yet, so SmartScreen may warn the first time: **More info › Run anyway**.

What works on Windows: the board, consoles for every agent (ConPTY; the Shell agent is PowerShell), live Claude Code status through its hooks (run in PowerShell), notes, Git panel, voice, the `paddock` command inside Paddock consoles, opening an agent in Windows Terminal or cmd, Pause all (suspends each console's process tree), outside Claude Code sessions as cards and jumping to their window (Windows Terminal, cmd, PowerShell), the System widget (CPU, memory, disk, uptime) and the servers each agent opened (ports), and the plan meter (Claude's statusLine, in Git Bash or PowerShell).
Not on Windows yet: the apps dock, `paddock-run`, the Now playing card, and network speed, battery and temperature in the System widget.

### Requirements

- Windows 10 (1809 or newer) or Windows 11, x64.
- Optional: Claude Code for live agent status, Windows Terminal for "open outside".

### From source

```powershell
cd app
npm install
npx electron-rebuild -f -w node-pty
npm start
```

`npm run dist:win` builds the installer and the zip in `app\dist\`. CI (`.github/workflows/windows.yml`) builds them on a Windows runner, installs the real `.exe` and runs `app/prueba/windows/vm-win.js` against it.

## Linux

The Linux version (.deb, .rpm, AppImage, Arch PKGBUILD) lives in [paddock-linux](https://github.com/vurix-research/paddock-linux). This repo keeps the shared code and its Linux unit tests as a control.

## Why it exists

Running several terminal agents at once means switching windows to find out which one is waiting for you. Paddock puts them all on one board and tells you who is working, who needs you and who is done.

It is a monitor and a shortcut. Agents in their own terminals keep running if Paddock is closed or crashes; consoles opened inside the board close with it. Clicking a card takes you to the real terminal.

## Cost

Paddock is free and MIT licensed. It ships no AI of its own: each agent is the CLI you already have installed and logged in, with your own subscription or API key.

There is no Paddock server, account, analytics or auto-update. Settings and boards stay in `%APPDATA%\paddock-terminal-dashboard`. On its own it only checks GitHub for a new version (you can turn that off), reads the CI status of your repositories if you use `gh` and, once you set them up, syncs Notion or sends phone notices. AI summaries in the Pit wall and dictation are off until you turn them on. Everything, with what is sent, is in [SECURITY.md](.github/SECURITY.md#privacy).

## Usage

Start Paddock, then start agents as usual or press **T** for a new Claude Code session. Claude Code sessions in other terminals appear on the board as cards. Click a card to jump to its terminal; use the order bar (`/`) to send `@name text`. Press `?` for all shortcuts.

The `paddock` command talks to the running app (`paddock list`, `paddock send`, `paddock jump`, `paddock back`, `paddock key ...`). Run `paddock` with no arguments for the full list.

Every key, feature, command and setting is described in the [guide](docs/guide.md).

## License

MIT, Copyright (c) 2026 Vurix Research. See [LICENSE](LICENSE).

Bundled fonts: Mona Sans and JetBrains Mono, under the SIL Open Font License 1.1 (`renderer/fuentes/`).
