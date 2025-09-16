The terminal multiplexer is **Tmux**. The configuration in `tmux/tmux.conf` focuses on aesthetics and usability.

* **Prefix Key**: The default `Ctrl+b` is remapped to the more ergonomic **`Ctrl+s`**.
* **Theme**: Uses the **Catppuccin (Mocha flavor)** theme via the `catppuccin/tmux` plugin.
* **Plugins**: Managed by **TPM** (Tmux Plugin Manager).
    * To install plugins: Start Tmux and press **`Ctrl+s + I`**.
* **Navigation**: Vim-style pane switching is enabled with `h/j/k/l` (no prefix needed).
* **Mouse Support**: Mouse mode is enabled for scrolling and pane selection.
* **Status Bar**: The status bar is positioned at the top of the screen.