Window management on macOS is handled by a combination of **Aerospace** (a tiling window manager) and **skhd** (a hotkey daemon).

## Aerospace (Tiling Window Manager)

Aerospace provides powerful tiling window management capabilities. The configuration is in `aerospace/aerospace.toml`.

* **Modifier Key**: The primary modifier key is **`Alt`**.
* **Layouts**: Switch between `tiles` and `accordion` layouts with `Alt+/` and `Alt+,`.
* **Window Focus**: Use `Alt + h/j/k/l` to focus windows in a Vim-like manner.
* **Moving Windows**: Use `Alt + Shift + h/j/k/l` to move windows.
* **Workspaces**:
    * Switch to workspaces with `Alt + 1-9`.
    * Move the focused window to a workspace with `Alt + Shift + 1-9`.
* **Startup**: Automatically starts `sketchybar` and `borders` on launch.

## skhd (Hotkey Daemon)

`skhd` is used to override default macOS keybindings and create custom application launchers. The configuration is in `skhd/skhdrc`.

### Disabled macOS Shortcuts
Many default macOS `Cmd` and `Alt` shortcuts are disabled to prevent conflicts with Aerospace and other tools. This includes:
* `Cmd+q` (quit), `Cmd+w` (close), `Cmd+h` (hide), `Cmd+m` (minimize).
* `Alt+Arrow Keys` (word-wise cursor movement, now handled by the terminal/editor).

### Application Launchers
* `Cmd+Shift+t`: Opens Kitty
* `Cmd+Shift+b`: Opens Microsoft Edge
* `Cmd+Shift+s`: Opens Spotify
* `Cmd+Shift+m`: Opens Messages