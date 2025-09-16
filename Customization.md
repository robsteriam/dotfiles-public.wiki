# Customization Guide

One of the best parts of a dotfiles repository is making it your own. Here’s a guide to customizing the most important parts of this setup.

## Fork the Repository

First, you should **fork** this repository. This allows you to make changes and keep them in your own version-controlled repo.

## Key Files to Edit

### 1. Aerospace (`~/dotfiles/aerospace/aerospace.toml`)

This is where most of the personalization happens.

- **Monitor Names:**
  - Run `aerospace list-monitors` in your terminal to see the names of your connected displays.
  - Update the monitor names in the `[gaps]` and `[workspace-to-monitor-force-assignment]` sections to match your hardware.

- **Startup Applications:**
  - Find the `after-startup-command` array and change the commands to launch your preferred status bar, wallpaper tool, or other apps.

- **App-to-Workspace Rules:**
  - Scroll to the bottom to the `[[on-window-detected]]` sections.
  - Run `aerospace list-apps` to find the `app-name` of your applications.
  - Change the regex patterns to automatically move your favorite apps to your desired workspaces.

### 2. Sketchybar (`~/dotfiles/sketchybar/sketchybarrc`)

- This file controls the entire appearance and logic of your status bar.
- You can change colors, icons, fonts, and what system information is displayed (e.g., battery, time, WiFi).
- Refer to the [Sketchybar documentation](https://felixkratz.github.io/SketchyBar/) for detailed guidance.

### 3. Neovim (`~/dotfiles/nvim/`)

- **Adding a Plugin:** Create a new file in `lua/plugins/` (e.g., `lua/plugins/my-plugin.lua`) and add the plugin specification there. LazyVim will automatically load it.
- **Changing Options:** You can modify the default LazyVim options by creating a file like `lua/config/options.lua`.
- Refer to the [LazyVim documentation](https://www.lazyvim.org/configuration/customization) for more info.