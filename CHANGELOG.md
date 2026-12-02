# Changelog

## 0.4.0

- The panel works on macOS, Linux and Windows. Windows has no `realpath`, so the plugin reads a path as written there.
- The editor server stops after four hours. The panel starts the next server when you need it.
- The plugin no longer refuses to draw the page on a system other than macOS.
- The repository has a guide, a demo, a security policy and CI.

## 0.3.0

- The plugin is a set of focused modules, not one script.
- The panel shows the editor as soon as the server answers, even when the panel view changed.
- The editor opens at the line and the column that the tool asks for.
- The editor keeps its theme and window state across opens.

## 0.1.0

- First release: the panel, the tool `editor_open`, and `kg vscodium open`.
