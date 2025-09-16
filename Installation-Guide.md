# Installation Guide

This guide covers the full installation process for the dotfiles on a macOS system.

## Step 1: Prerequisites

1. **Homebrew:** This setup relies on [Homebrew](https://brew.sh/) for installing almost all the required software. If you don't have it, install it first.

The only initial requirement is **Homebrew**. If you don't have it installed, run the following command:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

## Step 2: Clone the Repository

Clone the dotfiles into the correct directory, `~/dotfiles`. The `stow` commands below assume this specific location.

Install git via Homebrew

```bash
brew install git
```

Clone the Repository

```bash
git clone [https://github.com/robsteriam/dotfiles-public.git](https://github.com/robsteriam/dotfiles-public.git) ~/dotfiles
```

## Step 3: Install All Dependencies

All required packages, fonts, and applications are defined in the `Brewfile`. Navigate into the cloned directory and use `brew bundle` to install everything.

```bash
cd ~/dotfiles
brew bundle install
```

This will install `stow`, `zsh`, `neovim`, `aerospace`, `sketchybar`, the **FiraCode Nerd Font**, and all other dependencies automatically.

## Step 4: Create Symbolic Links with Stow

These dotfiles are managed by **GNU Stow**. The `.stowrc` file is configured to automatically target your `~/.config` directory.

From within the `~/dotfiles` directory, run the following command to symlink all application configs:

```bash
stow .
```

This command iterates through each folder (like `zsh/`, `tmux/`, etc.) and creates the necessary links in the correct locations.

## Step 5. Post-Installation

1. Set Zsh as Default Shell:

```bash
chsh -s $(which zsh)
```
You will need to log out and log back in for this to take effect.

2. Install Tmux Plugins:
Start `tmux` and press `Prefix + I` (your prefix is `Ctrl+s`) to install the plugins defined in `tmux.conf`.