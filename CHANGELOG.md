# Changelog

## 0.4.0

- The panel works on macOS, Linux and Windows. Windows has no `realpath`, so the plugin checks a path as written there, and the editor follows a link or junction inside a folder.
- The editor server stops after four hours. The panel starts the next server when you need it.
- The plugin no longer refuses to draw the page on a system other than macOS.
- The repository has a guide, a demo, a security policy and CI.

## 0.3.0

- The plugin is a set of focused modules, not one script.
- The panel shows the editor as soon as the server answers, even when the panel view changed.
- The editor opens at the line and the column that the tool asks for.
- The editor keeps its theme and window state across opens.

## 0.2.2

- The panel shows the editor as soon as the server answers, even when the panel view changed.

## 0.2.1

- The editor keeps its theme and window state across opens.

## 0.2.0

- The plugin shows VSCodium inside kagan's right panel. The panel follows its thread and shares one editor server.

## 0.1.0

- First release: the panel, the tool `editor_open`, and `kg vscodium open`.
