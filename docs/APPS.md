# Essential Applications

This page documents the **essential applications** I want available on day one of a fresh Arch Linux installation. The goal is not to be exhaustive, but to provide a **sane, minimal baseline** so I don’t have to rediscover tools on every setup.

> **Note**: The authoritative and up‑to‑date package list lives in my dotfiles. This section is intentionally curated and stable.

## 1. Core System & Shell Environment

Foundational tools that define the interactive system experience.

### 1.1 Shell & Session

- **`zsh`** — Primary shell
- **`zinit`** — Zsh plugin manager (fast, lazy-loaded)
- **`starship`** — Cross-shell, fast, minimal prompt
- **`tmux`** — Terminal multiplexer for persistent workflows

### 1.2 Dotfiles & System Insight

- **`stow`** — Symlink-based dotfile management
- **`btop`** — Modern resource monitor (CPU, memory, disks, processes)
- **`fastfetch`** — Lightweight system information display

## 2. Terminal & Navigation

### 2.1 Terminals

- **`alacritty`** — GPU-accelerated terminal emulator

### 2.2 File Management & Navigation

- **`yazi`** — Fast TUI file manager with image previews
- **`dolphin`** — GUI file manager (fallback for complex operations)
- **`z`** — Directory jumping based on frequency

### 2.3 Archiving & Data

- (Provided by base/system packages; no heavy GUI archivers by default)

## 3. Development Tools

### 3.1 Editors & IDEs

- **`nvim`** — Primary editor
- **`lazyvim`** — Opinionated Neovim distribution
- **`vscode`** — GUI editor for debugging, extensions, and collaboration

### 3.2 Version Control

- **`git`** — Distributed version control
- **`lazygit`** — TUI for Git workflows

### 3.3 Toolchains & Environments

- **`nix`** — Reproducible development environments
- **`direnv`** - Per-project environment loading
- **`opencode`** — Lightweight code exploration / reference tool
- **`task`** - Modern `make` replacement for workflow automation (alternative `just`)

### 3.4 API & Networking

- **`postman`** - API testing and inspection tool
- **`httpie`** - CLI HTTP client

## 4. Internet & Communication

### 4.1 Browsers

- **`firefox`** — Primary browser
- **`chromium`** — Secondary / compatibility browser
- **`tor-browser`** — Privacy-focused browsing
- **`w3m`** — Terminal-based web browser

### 4.2 Mail

- **`thunderbird`** — GUI email client
- **`mutt`** — Terminal-based email client

### 4.3 Messaging & Collaboration

- **`slack`** — Work communication
- **`discord`** — Community and voice chat
- **`weechat`** — Terminal IRC client
- **`caprine`** — Facebook Messenger client

### 4.4 Video Conferencing

- **`zoom`** — Video meetings and screen sharing
- **`google-meet`** — Web-based video conferencing (browser-based)

### 4.5 News & Reading

- **`newsboat`** — Terminal RSS reader

## 5. Media & Documents

### 5.1 Audio & Music

- **`cmus`** — Terminal music player
- **`spotify-launcher`** — Spotify client wrapper
- **`cava`** — Audio visualizer
- **`playerctl`** - Media key control

### 5.2 Video

- **`mpv`** — Minimal, powerful video player
- **`vlc`** — Feature-complete media player (fallback)

### 5.3 Images & PDFs

- **`imv`** — Lightweight image viewer (Wayland-native)
- **`zathura`** — Minimal PDF viewer

### 5.4 Notes & Writing

- **`obsidian`** — Markdown-based knowledge base
- **`xournalpp`** — Handwritten notes and PDF annotations

## 6. Productivity & Organization

- **`todoist`** — Task management
- **`notion`** — Project and documentation workspace
- **`gnucash`** — Personal finance management

## 7. Networking, Security & Secrets

- **`gopass`** — Password manager (GPG-backed)
- **`age`** - Simple modern encryption
- **`ufw`** — Uncomplicated firewall

## 8. Wayland & Sway Environment

Core compositor and essential addons for a usable Wayland desktop.

### 8.1 Sway Core

- **`sway`** — Wayland compositor (i3-compatible)
- **`swaybg`** — Wallpaper handler
- **`swayidle`** — Idle management
- **`swaylock`** — Screen locker

### 8.2 Bars, Launchers & Notifications

- **`waybar`** — Status bar
- **`rofi`** — Application launcher
  - **`rofi-calc`** — Calculator mode
  - **`rofi-emoji`** — Emoji picker
- **`mako`** — Wayland notification daemon

### 8.3 Display & Power

- **`brightnessctl`** — Backlight control
- **`swayosd`** _(optional)_ — On-screen display for volume/brightness

### 8.4 Screenshots & Recording

- **`grim`** — Screenshot utility
- **`slurp`** — Region selection helper
- **`wf-recorder`** — Screen recording

### 8.5 Clipboard

- **`wl-clipboard`** — Wayland clipboard utilities

### 8.6 Optional / Compatibility

- **`xorg-xwayland`** — X11 application compatibility
- **`xdg-desktop-portal-wlr`** - Needed for screen sharing
- **`eww`** _(optional)_ — Custom widgets and panels

## 9. Audio, Bluetooth & System Services

- **`pipewire`** — Audio and video routing
- **`pipewire-pulse`** — PulseAudio compatibility layer
- **`bluez`** — Bluetooth stack

## 10. Other

Attaching some references for useful applications and scripts:

- [Sway - add-ons](https://github.com/swaywm/sway/wiki/Useful-add-ons-for-sway)
- [Sway - scripts (1)](https://github.com/OctopusET/sway-contrib)
- [Sway - scripts (2)](https://github.com/OctopusET/sway-contrib)
- [GitHub - awesome-rust-tools](https://github.com/unpluggedcoder/awesome-rust-tools)
