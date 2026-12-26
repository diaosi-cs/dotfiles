# dotfiles

My personal, minimal Hyprland (Lua), Waybar, and Dunst dotfiles for Arch Linux.

## Overview

This is a lightweight setup focused only on the essentials needed for a comfortable, working desktop. Rather than heavily ricing everything it sticks to practical basics like a lock screen, power menu, night light, automatic sleep, wallpaper, notifications, and a status bar.

I also don't plan on adding more files to this setup, though I do plan on tweaking the existing ones over time.

## Requirements

The full package list and system setup can be found in [`arch-postinstall-scripts`](https://github.com/diaosi-cs/arch-postinstall-scripts/), including core components such as `hyprland`, `waybar`, `dunst`, `hyprlock`, `hypridle`, `hyprsunset`, `hyprpaper`, and `hyprlauncher`, though not all apps may be required for this.

## What's Included

- `hyprland.lua` — Main Hyprland configuration
- `hyprlock.conf` — Lock screen configuration
- `hypridle.conf` — Automatic sleep and idle management
- `hyprsunset.conf` — Night light / screen color temperature settings
- `hyprpaper.conf` — Wallpaper setup
- `dunstrc` — Dunst configuration (launched via `dunst -config ~/.config/hypr/dunstrc`)
- `config.jsonc` — Waybar configuration (launched via `waybar -c ~/.config/hypr/config.jsonc`)
- `power_menu.xml` — GTK menu layout for Waybar's `custom/power` module
- `wp.jpg` — Desktop wallpaper
- `LICENSE` — Repository license
- `README.md` — This file

## Usage

1. Back up any existing files in `~/.config/hypr/`.
2. Clone the repository into `~/.config/hypr/`:
   ```bash
   git clone [https://github.com/diaosi-cs/dotfiles](https://github.com/diaosi-cs/dotfiles) ~/.config/hypr
