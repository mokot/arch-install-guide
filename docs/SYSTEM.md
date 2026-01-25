# System Configuration & Layout

I aim for a clean, scalable, and reproducible system layout for any Linux environment, fully aligned with the [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir/latest/), while also supporting:

- Personal vs work separation
- Clear distinction between system scripts, user scripts, and project tooling
- Centralized dotfiles management
- Long-term maintainability and portability

## 1. Home Directory Layout

A well-defined directory layout is essential for maintainability. All user directories are based on the [XDG user directories](https://wiki.archlinux.org/title/XDG_user_directories) specification:

```text
$HOME
├── .cache/
├── .config/
├── .dotfiles/
├── .local/
│   ├── bin/
│   ├── share/
│   └── state/
├── Desktop/
├── Documents/
├── Downloads/
├── Music/
├── Pictures/
├── Public/
├── Templates/
└── Videos/
```

To manage these standard directories, I use `xdg-user-dirs`, which generates localized versions of the directories within the user’s home directory and maintains a configuration file at `$XDG_CONFIG_HOME/user-dirs.dirs`. You can install it and create the default localized user directories in `$HOME` as follows:

```bash
pacman -S xdg-user-dirs
xdg-user-dirs-update
```

In addition to the default directories, I like to create a `Projects` folder and work-specific directories to keep my development environments completely separated.

## 2. XDG Base Directory Specification

[XDG base directory specification](https://wiki.archlinux.org/title/XDG_Base_Directory) defines a set of environment variables that are [supported](https://wiki.archlinux.org/title/XDG_Base_Directory#Support) defines a set of environment variables that many applications support. These should be defined in your shell profile (`.zshenv`):

### 2.1 User Directories

| Variable          | Purpose                                                                                  | Default              |
| ----------------- | ---------------------------------------------------------------------------------------- | -------------------- |
| `XDG_CONFIG_HOME` | User-specific configuration files (analogous to `/etc`)                                  | `$HOME/.config`      |
| `XDG_CACHE_HOME`  | Non-essential cached data (analogous to `/var/cache`)                                    | `$HOME/.cache`       |
| `XDG_DATA_HOME`   | User-specific data files (analogous to `/usr/share`)                                     | `$HOME/.local/share` |
| `XDG_STATE_HOME`  | Application state data (logs, history, layouts, undo history)                            | `$HOME/.local/state` |
| `XDG_RUNTIME_DIR` | User-specific non-essential runtime files (sockets, named pipes, temporary runtime data) | `/run/user/$UID`     |

**Notes:**

- `$XDG_STATE_HOME` is for state that should persist across restarts but is not important enough to go in `$XDG_DATA_HOME`.
- `$XDG_CACHE_HOME` can safely be cleared periodically.

### 2.2 System Directories

These are preference-ordered sets (separated with `:`) of directories for configs and data:

| Variable          | Purpose                                       | Default                       |
| ----------------- | --------------------------------------------- | ----------------------------- |
| `XDG_DATA_DIRS`   | Directories to search for system-wide data    | `/usr/local/share:/usr/share` |
| `XDG_CONFIG_DIRS` | Directories to search for system-wide configs | `/etc/xdg`                    |

### 2.3 Custom Directories

I define `XDG_BIN_HOME` for **user-specific executables**:

```bash
export XDG_BIN_HOME="$HOME/.local/bin"
export PATH="$XDG_BIN_HOME:$PATH"
```

**Notes:**

- `$HOME/.local/bin` may contain architecture-specific binaries; if `$HOME` is shared between systems, be aware of potential compatibility issues.
- All personal scripts, CLI utilities, and development helpers should reside here.

## 3. Dotfiles

All user and system configurations are versioned in a **centralized dotfiles repository** in the form of [dotfiles](https://wiki.archlinux.org/title/Dotfiles) directory. My layout:

```text
.dotfiles/
├── .config/
│   ├── sway/
│   ├── ...
│   └── zsh/
├── .local/
│   ├── bin/          # User scripts and executables
│   └── share/        # Fonts, icons, themes, wallpapers, stateful data
├── .system/
│   ├── pacman/       # Package lists
│   ├── ...
│   ├── scripts/      # Installation/bootstrap/maintenance scripts
│   └── systemd/      # User/system services and timers
├── docs/
└── README.md
```

- `.config/` → user-level application configs
- `.local/bin/` → personal scripts, CLI utilities, dev helpers
- `.local/share/` → fonts, icons, GTK/QT themes, wallpapers, persistent app data
- `.system/` → system-level configs; to be manually deployed to `/etc`, `/usr/local/bin`, `/etc/systemd/system`, etc.efinitions

### 3.1 Managing Dotfiles

I keep dotfiles **plain and simple** using [GNU Stow](https://www.gnu.org/software/stow/manual/stow.html).

```bash
alias dotfiles='/usr/bin/git --git-dir="$HOME/.dotfiles/" --work-tree="$HOME"'
dotfiles config status.showUntrackedFiles no
```

- Pull the repo and generate symlinks with `stow`:

```bash
cd ~/.dotfiles
stow .config
stow .local
stow .system
```
