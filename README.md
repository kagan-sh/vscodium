<h3 align="center">
  <img src="docs/assets/logo.svg" width="80" alt="VSCodium" /><br />
  VSCodium
</h3>

<p align="center">A VSCodium editor in kagan's right panel</p>

<p align="center">
  <a href="#install">Install</a> · <a href="#usage">Guide</a> · <a href="https://kagan.sh">kagan.sh</a>
</p>

<p align="center">
  <img src="docs/assets/demo.gif" alt="VSCodium in kagan" width="900" />
</p>

---

VSCodium is a plugin for [kagan](https://kagan.sh). It shows a VSCodium editor in the right panel and gives the agent one tool, `editor_open`. The panel follows the thread on screen. One editor server serves the whole app.

## Install

1. Install VSCodium.
2. Put the CLI launcher `bin/codium` on PATH. On macOS, run **Shell Command: Install 'codium' command in PATH** in VSCodium; that command is macOS-only. On Linux, add the install's `bin` folder (for example `/opt/VSCodium-linux-x64/bin`) to PATH. The top-level `codium` file in the Linux tarball starts the desktop app, ignores `serve-web` and prints no `--version`; when that file exits without printing a version, the panel names it instead of the launcher.
3. Run this command:

```bash
kg plugin install kagan-sh/vscodium
```

Approve these powers:

| Power | Why |
| --- | --- |
| Runs `codium` with your environment | Starts the editor server. With your environment, `ELECTRON_OZONE_PLATFORM_HINT=x11` set where kagan starts reaches it. The grant passes every variable kagan has to `codium`, its extensions included, so tokens in your environment and the AppImage's own variables (`APPDIR`, `APPIMAGE`) reach it too. The grant has no narrower form in kagan v0.22.1. |
| Runs `realpath` | Finds where a file really is. Windows has no `realpath`. |
| Runs `git` | Lists the worktrees of your folders. |
| Talks to 127.0.0.1, ports 47321 to 47323 | Checks that the server is up. |
| Areas `process` and `threads` | Starts `codium` and reads the folder of a thread. |

## Usage

| Step | Action |
| --- | --- |
| Open the panel | Click the VSCodium tab in the right sidebar. |
| Open with the keyboard | Run `VSCodium: open`. |
| Open another folder | Run `kg vscodium open [--environment <id>] [<folder>]`. |
| Change the folder | Select another thread. The panel shows that folder. |

## For agents

`editor_open` opens a file and puts the cursor on a line and a column.

| Input | Value |
| --- | --- |
| `path` | A relative path inside the folder of the thread, or an absolute path inside a project or environment that the window lists. |
| `line` | Optional. A whole number, 1 or more. |
| `column` | Optional. It needs `line`. |

- The tool refuses a path outside those folders.
- On macOS and Linux, it also refuses a path that leaves them through a link.
- On Windows, the check keeps the path as written. The editor follows a link or junction inside the folder, so a file behind the link can open.
- If the thread is not on screen, the file opens when the panel is shown next. The plugin keeps one request per thread for 10 minutes.
- The tool answers with the file and the position that it opened.

## Platforms

| System | Supported | Notes |
| --- | --- | --- |
| macOS | Yes | The editor keeps its theme and window state on macOS 14 or later. |
| Linux | Yes | The editor starts with its default theme at each open. |
| Windows | Yes | The plugin reads a path as written. The editor follows a link or junction inside the folder, so a file behind it can open, and a missing folder opens empty. The editor starts with its default theme at each open. |

### Wayland

The panel starts `codium serve-web`, which is Electron. On a Wayland session where Electron cannot
open its display (Hyprland, for example) the start fails with "Failed to connect to Wayland display".
Start kagan itself with:

```bash
ELECTRON_OZONE_PLATFORM_HINT=x11 kagan
```

The hint is read by the editor process from its environment. A started program gets an allowlisted
environment, so the plugin asks for your whole environment for `codium` (`"env": "inherit"` in
`kagan.json`, which you approve at install); a hint you set here then reaches `codium serve-web`. The grant passes every variable kagan has to `codium`, its extensions included, so tokens in your environment and the AppImage's own variables (`APPDIR`, `APPIMAGE`) reach it too. The grant has no narrower form in kagan v0.22.1.

The desktop binary in the tarball can open a window on that session instead of exiting, and the panel
cannot name it then. If a VSCodium window opens instead, PATH points at the desktop binary: close it
and add the install's `bin` folder.

## Limits

The panel runs the VSCodium you installed. It cannot download and run its own copy yet, because the
kagan plugin host stops two parts of that:

- **The download.** A plugin `fetch` gets at most 8 MiB per response, and the smallest CLI build is
  8.9 MB (the desktop build is about 200 MB). A plugin can also write at most 8 MiB per file, so it
  cannot save the archive either.
- **The launch.** `powers.run` names programs on PATH. It cannot name a binary inside the plugin's
  own data folder, so a copy the plugin downloaded could not be started.

These need kagan core powers. [Limits](docs/limits.md) has the detail.

## Docs

- [Limits](docs/limits.md): what the plugin cannot do yet, and why.
- [Changelog](CHANGELOG.md)
- [Security](SECURITY.md)

## License

MIT
