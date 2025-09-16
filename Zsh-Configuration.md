# Zsh Configuration

The shell is configured using **Zsh**. The main configuration is `zsh/.zshrc`, which sets up the environment, plugins, and aliases.

## Prompt

The prompt is powered by **Starship**. The configuration in `starship/starship.toml` sets the theme to **Catppuccin Macchiato** and customizes the prompt symbols.

* **Success Symbol**: `󰄛 ❯` (in green and peach)
* **Error Symbol**: `󰄛 ❯` (in red and peach)

## Plugins

Plugins are sourced manually in the `.zshrc` file to keep the setup lightweight.

* **zsh-autosuggestions**: Provides fish-like autosuggestions as you type.
* **zsh-syntax-highlighting**: Enables real-time syntax highlighting in the terminal.
* **fzf**: The `.zshrc` sources `fzf` for powerful fuzzy-finding capabilities.

## Aliases

The `.zshrc` file contains numerous aliases for efficiency, categorized as follows:

### General & System
* `c`: `clear`
* `h`: `history`
* `brewup`: `brew update && brew upgrade`
* `path`: Prints the `$PATH` variable with each directory on a new line.

### File System & `ls`
* **Colored `ls`**: Enabled via `dircolors` using the custom theme in `dircolors/.dircolors`.
* `ll`: `ls -la --color=auto`
* `la`: `ls -A --color=auto`
* `lu`: `du -sh * | sort -h` (lists disk usage of files/folders, sorted by size)
* `lt`: `ls -t -1 -long --color=auto` (lists files sorted by time)
* `ld`: `ls -d */ --color=auto` (lists only directories)

### Directory Navigation
* `1d` to `5d`: Quickly go up 1 to 5 directory levels (e.g., `2d` is `cd ../..`).

### Git
* `gs`: `git status`
* `gb`: `git branch`
* `gl`: `git log --oneline`
* `gpom`: `git push origin main`