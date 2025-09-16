---

### Page 3: `Software & Tools.md`

```markdown
# Software & Tools

This section provides an overview of the main software components and how they are configured.

## Window Manager: Aerospace

Aerospace is the tiling window manager that automatically organizes windows into layouts without overlapping.

- **Configuration File:** `~/.config/aerospace/aerospace.toml`
- **Key Features:**
    - **Workspaces:** Pre-defined workspaces (1-9, A-D) for organizing applications.
    - **App Rules:** Automatic assignment of applications to specific workspaces (e.g., all development tools open on Workspace 'A').
    - **Monitor Assignment:** Workspaces A-D are pinned to a specific monitor for a consistent multi-monitor experience.
    - **Gaps:** Customizable gaps between windows for visual separation.

## Editor: Neovim (LazyVim)

This setup uses Neovim with the LazyVim distribution, which provides a sensible, pre-configured environment that is easy to extend.

- **Configuration Directory:** `~/.config/nvim/`
- **Key Features:**
    - **Plugin Management:** Handled by `lazy.nvim`. Custom plugins can be added in `lua/plugins/`.
    - **TODO Highlighting:** The `todo-comments.nvim` plugin is configured to highlight `TODO`, `NOTE`, and `FIXME` comments in `.toml` files and others.
    - **LSP & Autocomplete:** Pre-configured with Mason for easy language server installation.

## Status Bar: Sketchybar

Sketchybar provides the top status bar and is deeply integrated with Aerospace.

- **Configuration File:** `~/.config/sketchybar/sketchybarrc`
- **Key Features:**
    - **Workspace Indicator:** Dynamically shows the current and visible Aerospace workspaces.
    - **Customizable:** The look, feel, and information displayed can be heavily customized in the config file.

## Shell: Zsh

The shell environment is configured in `.zshrc`. It's kept lightweight and focuses on providing essential aliases and functions for a smooth command-line experience.