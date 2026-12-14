# dotfiles

My personal, minimal Hyprland (Lua) dotfiles for Arch Linux on Wayland.

## Overview

This is a lightweight setup focused only on the essentials needed for a comfortable, working desktop. Rather than heavily ricing everything (Waybar and Hyprlauncher are completely untouched and left at its default settings) it sticks to practical basics like a lock screen, power menu, night light, automatic sleep, wallpaper, and screenshots.

I also don't plan on adding more files to this setup, though I do plan on tweaking the existing ones over time.

## Requirements

The full package list and system setup can be found in [`arch-postinstall-scripts`](https://github.com/diaosi-cs/arch-postinstall-scripts/), including core components such as `hyprland`, `hyprlock`, `hypridle`, `hyprsunset`, and `hyprpaper`, though not all apps may be required for this.

## What's Included

- `hyprland.lua` — Main Hyprland configuration (keybinds, power menu, screenshot binds, core behavior)
- `hyprlock.conf` — Lock screen configuration
- `hypridle.conf` — Automatic sleep and idle management
- `hyprsunset.conf` — Night light / screen color temperature settings
- `hyprpaper.conf` — Wallpaper setup
- `wp.jpg` — Desktop wallpaper

## Usage

1. Back up any existing files in `~/.config/hypr/`.
2. Clone the repository:
   ```bash
   git clone https://github.com/diaosi-cs/dotfiles
