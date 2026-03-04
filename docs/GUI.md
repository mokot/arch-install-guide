# Graphical User Interface

See the ArchWiki’s general recommendations for graphical environments: [https://wiki.archlinux.org/title/General_recommendations#Graphical_user_interface](https://wiki.archlinux.org/title/General_recommendations#Graphical_user_interface).

Modern Linux systems typically use one of two **display server** architectures:

- [**Xorg**](https://wiki.archlinux.org/title/Xorg) – the traditional, long-standing open-source implementation of the X Window System (X11)
- [**Wayland**](https://wiki.archlinux.org/title/Wayland) – a newer display server protocol designed to replace X11, implemented by various compositors

Wayland offers several advantages over Xorg, including improved security, better handling of modern graphics workloads, reduced complexity, and active upstream development. Compatibility with legacy X11 applications is preserved through Xwayland, making Wayland a practical choice for daily use.

In the Wayland ecosystem, the role traditionally filled by a [**window manager**](https://wiki.archlinux.org/title/Window_manager) is handled by a [**compositor**](https://wiki.archlinux.org/title/Wayland#Compositors). This guide intentionally avoids full desktop environments and focuses on a minimal, composable setup.

Among the available options, we use [Sway](https://wiki.archlinux.org/title/Sway) (short for SirCmpwn’s Wayland compositor). It is a Wayland compositor designed to be a drop-in replacement for the X11 window manager [i3](https://wiki.archlinux.org/title/I3).

Why? Because is built around two core ideas:

- **Tiling window management** - windows are automatically arranged into efficient, non-overlapping layouts

- **Keyboard-driven workflow** - nearly all interaction is performed via keyboard shortcuts, enabling speed and focus

Sway brings the simplicity and efficiency of i3 to a modern Wayland-based environment. It is lightweight, highly configurable, and well-suited for users who prefer a clean, distraction-free desktop.

Rather than duplicating the excellent existing documentation, refer to the official resources:

- [Sway GitHub Wiki](https://github.com/swaywm/sway/wiki)
- [ArchWiki - Sway](https://wiki.archlinux.org/title/Sway)

Below is a concise overview of the essential steps and commands used during installation.

## 1. Pre-Installation

For optimal performance, it is recommended to install hardware acceleration and graphics-related packages appropriate for your system. The following example targets Intel GPUs:

```bash
pacman -S \
    intel-ucode \
    vulkan-intel \
    intel-media-driver \
    libva-intel-driver \
    intel-gpu-tools
```

Adjust these packages accordingly if you are using AMD or NVIDIA hardware.

## 2. Installation

Install Sway:

```bash
pacman -S sway
```

> _**Warning:** The default application launcher is `wmenu`, and the default terminal emulator is `foot`. Before starting it for the first time, either install these packages or update your configuration to use alternatives._

### 2.1 Starting Automatically on Login

Since no [display manager](https://wiki.archlinux.org/title/Display_manager) is used, Sway must be started manually from a TTY session. To automatically start it upon login, add the following snippet to your shell initialization file (e.g. `~/.zlogin`):

```bash
if [ -z "$WAYLAND_DISPLAY" ] && [ "$XDG_VTNR" -eq 1 ]; then
    exec sway
fi
```

This ensures Sway starts only on the first virtual terminal and avoids nested sessions.

## 3. Configuration

The recommended location for the configuration file is `~/.config/sway/config`. Create the directory and copy the default configuration as a starting point:

```bash
mkdir -p ~/.config/sway
cp /etc/sway/config ~/.config/sway/config
```

From here, you can customize keybindings, input devices, outputs, bars, and startup applications. For detailed configuration options and examples, check the references.

My configuration can be found in [dotfiles](https://github.com/mokot/dotfiles).

## 4. Add-ons

To extend functionality and improve usability, the following [apps and scripts](https://github.com/swaywm/sway/wiki/Useful-add-ons-for-sway) are used:

- `waybar` - customizable status bar, displaying system information such as workspaces, CPU, memory, battery, network, and audio
- `swaylock` - screen locking utility, used to secure the session when the system is idle or manually locked
- `swayidle` - idle management daemon, used to trigger actions such as screen locking, display power-off (DPMS), or system suspend after inactivity
- `swaybg` - wallpaper utility, used to set background images or solid colors for outputs
- `rofi` - fast application launcher and window switcher
  - `rofi-calc` – calculator mode plugin for quick calculations
  - `rofi-emoji` – emoji picker plugin for inserting Unicode emojis
- `alacritty` - GPU-accelerated terminal emulator focused on performance and simplicity
- `mako` - notification daemon, providing desktop notifications for applications
- `brightnessctl` - command-line utility to control display backlight and LED brightness, commonly bound to keyboard shortcuts
