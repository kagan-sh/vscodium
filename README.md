<h3 align="center">
  <img src="docs/assets/logo.svg" width="80" alt="VSCodium" /><br />
  VSCodium
</h3>

<p align="center">A VSCodium editor in kagan's right panel</p>

<p align="center">
  <a href="#install">Install</a> · <a href="docs/limits.md">Guide</a> · <a href="https://kagan.sh">kagan.sh</a>
</p>

<p align="center">
  <img src="docs/assets/demo.gif" alt="VSCodium in kagan" width="900" />
</p>

---

VSCodium is a plugin for [kagan](https://kagan.sh). It shows a VSCodium editor in the right panel and gives the agent one tool, `editor_open`. The panel follows the thread on screen. One editor server serves the whole app.

## Install

```bash
kg plugin install kagan-sh/vscodium
```

1. Install VSCodium.
2. In VSCodium, run **Shell Command: Install 'codium' command in PATH**.
3. Run the command above.

Approve these powers:

| Power | Why |
| --- | --- |
| Runs `codium` | Starts the editor server. |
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

- The tool refuses a path outside those folders. It also refuses a path that leaves them through a link.
- If the thread is not on screen, the file opens when the panel is shown next. The plugin keeps one request per thread for 10 minutes.
- The tool answers with the file and the position that it opened.

## Platforms

| System | Supported | Notes |
| --- | --- | --- |
| macOS | Yes | The editor keeps its theme and window state on macOS 14 or later. |
| Linux | Yes | The editor starts with its default theme at each open. |
| Windows | Yes | Windows has no `realpath`. The plugin reads the path as written, so a link inside a folder is not followed. |

## Docs

- [Limits](docs/limits.md): what the plugin cannot do yet, and why.
- [Changelog](CHANGELOG.md)
- [Security](SECURITY.md)

## License

MIT
