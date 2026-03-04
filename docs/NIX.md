<div align="center">
  <img src="../static/nix-logo.png" alt="Nix Linux Logo" width="420">
</div>

# Nix and Development Environments

No need to worry. I am not installing NixOs (yet). This guide explains how to use the **[Nix](https://nix.dev/) package manager** on **Arch Linux** strictly for **development environments**. Alternatively you can use [`devbox`](https://github.com/jetify-com/devbox) that uses Nix underneath, but is much more simple to set up.

The goal is to achieve **reproducible, declarative, and isolated development setups**, while keeping Arch in charge of your base system.

## 1. Overview

Why [Nix alongside Arch](https://wiki.archlinux.org/title/Nix)? This combination is excellent for:

- **Reproducible development environments**
- **Per-project dependency isolation**
- **Declarative configuration** (no more "works on my machine")
- Ability to install **multiple versions** of the same tool side-by-side

A common split of responsibility:

| Responsibility                           | Tool   |
| ---------------------------------------- | ------ |
| Kernel, drivers, DE/WM, system services  | pacman |
| Compilers, SDKs, language runtimes, CLIs | nix    |

## 2. Installation

Install Nix:

```bash
pacman -S nix
```

Enable and start the Nix daemon:

```bash
systemctl enable nix-daemon.service
```

Verify installation:

```bash
nix --version
```

After installation, you must manually add Nix to your `PATH` (if installed manually). Add this to your shell config (`~/.zprofile`):

```bash
export PATH="$HOME/.nix-profile/bin:$PATH"
```

To support [XDG base directory](https://wiki.archlinux.org/title/XDG_Base_Directory) specification set `use-xdg-base-directories = true` in your `/etc/nix/nix.conf`.

Optionally but recommended, add desktop integration:

```bash
export XDG_DATA_DIRS="$HOME/.nix-profile/share:$XDG_DATA_DIRS"
```

Add and update the unstable channel (recommended for dev tooling):

```bash
nix-channel --add https://nixos.org/channels/nixpkgs-unstable
nix-channel --update
```

If you plan to use [**flakes**](https://nixos.wiki/wiki/flakes), channels becomes optional.

Also, by default, Nix only uses one builder. Allow Nix to use as many jobs as the number of CPUs by adding `max-jobs = auto` to `/etc/nix/nix.conf`.

## 3. Basic Usage

Example of installing ad-hoc tools using `nix-env`:

```bash
nix-env -iA nixpkgs.hello
hello
```

Binary location will be in:

```
/nix/store/<hash>-hello-<version>/bin/hello
```

Remove it again:

```bash
nix-env --uninstall hello
```

List installed packages:

```bash
nix-env --query
```

List generations:

```bash
nix-env --list-generations
```

> _**Info:** `nix-env` is fine for experiments, but **not recommended for serious dev setups**. Prefer shells and flakes._

Spawn a temporary dev shell with dependencies using `nix-shell`:

```bash
nix-shell -p nodejs python311 git
```

Leave the shell:

```bash
exit
```

Shells are usually Bash by default. You can use [Zsh as default](https://wiki.archlinux.org/title/Nix#Zsh_integration_for_nix-shell). Note that shells are ephemeral, isolated and cause no global pollution.

In the modern workflow, enable flakes and the new CLI using `nix develop`:

Create or edit `/etc/nix/nix.conf`:

```conf
experimental-features = nix-command flakes
```

Restart the daemon:

```bash
sudo systemctl restart nix-daemon.service
```

Verify:

```bash
nix flake --help
```

## 4. Project Environments

Ideally we will use Nix for per-project dev shells (flakes). For example `flake.nix`:

```nix
{
  description = "My dev environment";

  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixpkgs-unstable";
  };

  outputs = { self, nixpkgs }:
  let
    system = "x86_64-linux";
    pkgs = import nixpkgs { inherit system; };
  in {
    devShells.${system}.default = pkgs.mkShell {
      packages = with pkgs; [
        nodejs
        python311
        git
      ];
    };
  };
}
```

Enter the environment:

```bash
nix develop
```

Everything inside the shell is reproducible.

Nix also allows you to have language-specific shells. For example:

**Python:**

```nix
pkgs.mkShell {
  packages = with pkgs; [
    python311
    python311Packages.poetry
  ];
}
```

**Node.js:**

```nix
pkgs.mkShell {
  packages = with pkgs; [
    nodejs_20
    yarn
  ];
}
```

**Rust:**

```nix
pkgs.mkShell {
  packages = with pkgs; [
    rustup
    pkg-config
    openssl
  ];
}
```

---

## 5. Integration

Using [development templates with Direnv](https://github.com/the-nix-way/dev-templates) is a very good combination. This allows you to automatically enter dev shells on `cd`.

Install:

```bash
pacman -S direnv
```

Hook into your shell:

```bash
eval "$(direnv hook zsh)"
```

Create `.envrc` in your project:

```bash
use flake
```

Authorize:

```bash
direnv allow
```

Now the environment loads automatically.

## 6. Maintenance

One of the main features is garbage collection. You can clean unused store paths:

```bash
nix-collect-garbage -d
```

Or as user only:

```bash
nix-collect-garbage
```

You can do updates with channels:

```bash
nix-channel --update
```

Or with flakes:

```bash
nix flake update
```
