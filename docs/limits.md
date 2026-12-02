# Limits

The plugin does the tasks below. Some editor tasks are not possible, because kagan's plugin API
does not have the necessary interface. Each item gives the reason and what you get.

## Editor

The agent tool `editor_open` opens a file at a line and a column. The agent cannot select text,
read the editor, run editor commands, or press keys. A kagan panel gives a plugin no channel to
the page, so the plugin cannot send commands to the editor.

## Folders and panels

The panel shows one folder at a time. A switch to the folder of another thread loads the page
again. kagan gives a plugin one right panel, so the plugin has one editor and not a group of them.

An explicit folder stays on screen until you select another thread. Use `kg vscodium open` for a
folder that is not the thread on screen.

## Other plugins

A plugin cannot ask this plugin to show a file. kagan has no call from one plugin to another
plugin's tool, so nothing else can put a file in this panel.

## Editor settings

The plugin does not change the settings of the editor. The panel shows your VSCodium server with
your own settings. A plugin cannot supply default settings.

## Page data

The editor keeps its theme and its window state across opens on macOS 14 or later. On Windows and
Linux, kagan ignores the page store and the page stays private, so the editor starts with its
default theme at each open.

## Paths

A relative path opens only inside the folder of the thread. An absolute path also opens inside
another project or environment that the window lists, or a git worktree of one.

On macOS and Linux, the plugin runs `realpath` and refuses a path that leaves those folders through
a link. Windows has no `realpath`, so on Windows the plugin reads the path as written:

- A link inside a folder is not followed. A file behind the link can open.
- A missing file opens as an empty editor.

## Server

The plugin starts one `codium serve-web` process for the whole app. Every thread shares it. The
process stops after four hours, and the panel starts a new one when you need it. When you quit
kagan or turn the plugin off, the process stops at the same time.

The plugin starts the server with `--accept-server-license-terms`. Read the VSCodium license terms
before you approve the plugin.

## Remote hosts

The editor runs on the computer that runs kagan. The panel does not connect to an editor on
another computer.
