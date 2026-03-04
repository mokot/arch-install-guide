<div align="center">
  <img src="./static/arch-logo.png" alt="Arch Linux Logo" width="420">
</div>

# Arch Linux Installation Guide

_My personal, reproducible Arch Linux installation guide._

This document describes **only the essentials required to install Arch Linux** on a modern system. Nothing more. Nothing less. Everything beyond a working base system is **out of scope** and should be configured afterwards.

## 1. Introduction

[Arch Linux](https://wiki.archlinux.org/title/Arch_Linux) is great. Re-installing it from scratch every once in a while... less so.

This document exists for one simple reason: **I want one place with all the commands, decisions, and steps I actually use.**

It is intentionally **not exhaustive**. When something is better explained elsewhere, I link to the source and move on.

Primary references:

- [Arch Wiki - Installation Guide](https://wiki.archlinux.org/title/Installation_guide)
- [Arch Wiki - General Recommendations](https://wiki.archlinux.org/title/General_recommendations)
- [Arch Wiki - Lenovo ThinkPad X1 Carbon (Gen 7)](https://wiki.archlinux.org/title/Lenovo_ThinkPad_X1_Carbon_%28Gen_7%29)

### 1.1 Philosophy & Scope

This guide **covers**:

- Official Arch ISO
- [UEFI](https://wiki.archlinux.org/title/Unified_Extensible_Firmware_Interface)-only systems
- [x86_64](https://en.wikipedia.org/wiki/X86-64) architecture
- GPT [partitioning](https://wiki.archlinux.org/title/Partitioning)
- Optional [LUKS encryption with LVM](https://wiki.archlinux.org/title/Dm-crypt/Encrypting_an_entire_system)
- [GRUB](https://wiki.archlinux.org/title/GRUB) bootloader
- Essential system configuration
- Hardware notes for [ThinkPad X1 Carbon Gen 7](<https://wiki.archlinux.org/title/Lenovo_ThinkPad_X1_Carbon_(Gen_7)>)

If you need anything else, the Arch Wiki has you covered, and it does a far better job explaining it than I ever could.

## 2. Fast Track (archinstall)

In recent years, the [**official guided installer**](https://wiki.archlinux.org/title/Archinstall) has improved significantly. Today, it can configure most of what is described in this guide, including disk layout, encryption, bootloader, networking, and users.

If you prefer a faster, less manual setup, I recommend using it as a baseline, and then applying only the additional configuration and opinionated tweaks described in the rest of this documentation.

You can launch the installer directly after booting the Arch ISO:

```bash
archinstall
```

## 3. Pre-Installation

This phase prepares your environment. No changes are made to your disk yet, but verifying your environment now prevents head-scratching later.

### 3.1 Acquire the Installation Image

Download the latest `.iso` file from the [Arch Download page](https://archlinux.org/download/).

Choose a **geographically close mirror** for faster downloads.

Example file name:

```text
archlinux-YYYY.MM.DD-x86_64.iso
```

Also download **one** of the following from the [same page](https://archlinux.org/download/#checksums):

- SHA256 checksum
- PGP signature (`.sig`)

### 3.2 Verify the Image

Verifying the image ensures it was not corrupted or tampered with. Skipping this step is a great way to debug imaginary problems later.

Verify checksum:

```bash
sha256sum archlinux-YYYY.MM.DD-x86_64.iso
```

Compare the output with the checksum listed on the download page.

Alternatively, verify PGP signature (recommended). If you are already on an Arch Linux system:

```bash
pacman-key -v archlinux-YYYY.MM.DD-x86_64.iso.sig
```

If verification succeeds, you are good to proceed.

### 3.3 Create a Bootable USB

Flash the ISO directly to a USB drive.

> _**Warning:** this will completely erase the target USB device._

Refer to the Arch Wiki for [platform-specific details](https://wiki.archlinux.org/title/USB_flash_installation_medium).

Identify the USB device:

```bash
lsblk
```

Use the **disk**, not a partition (e.g. `/dev/sdX`, **not** `/dev/sdX1`).

Write the image:

```bash
sudo dd \
    if=archlinux-YYYY.MM.DD-x86_64.iso \
    of=/dev/sdX \
    bs=4M \
    status=progress \
    oflag=sync
```

Wait for the prompt to return before unplugging.

### 3.4 Boot the Live Environment

1. Insert the USB drive
2. Power on the system
3. Enter the boot menu (ThinkPad: `F12`)
4. [Disable **Secure Boot**](https://wiki.archlinux.org/title/Unified_Extensible_Firmware_Interface/Secure_Boot#Disabling_Secure_Boot) if enabled (ThinkPad: `Security → Secure Boot → Set to "Disabled"`)
5. Select the `Arch Linux installation medium (x86_64, UEFI)`

After booting, you will be logged in as **root** and presented with a [**shell**](https://wiki.archlinux.org/title/Category:Command-line_shells).

### 3.5 Verify Boot Mode (UEFI)

Arch installation differs significantly between UEFI and BIOS. This guide assumes an [**UEFI**](https://wiki.archlinux.org/title/Unified_Extensible_Firmware_Interface) system.

Check if UEFI is active:

```bash
ls /sys/firmware/efi/efivars
```

If no errors occur and the directory exists, the system is booted in UEFI mode.

Alternatively, you can check [UEFI bitness](https://wiki.archlinux.org/title/Unified_Extensible_Firmware_Interface#UEFI_firmware_bitness):

```bash
cat /sys/firmware/efi/fw_platform_size
```

- `64` → 64-bit UEFI (ideal)
- `32` → 32-bit UEFI (supported, but limiting)
- No such file → legacy BIOS / CSM mode

> _**Warning:** if the system did not boot in UEFI mode, reboot and fix the firmware settings **before continuing**._

### 3.6 Set Console Keyboard Layout and Font

The default console keymap is US. Available layouts can be listed with:

```bash
localectl list-keymaps
```

To set the keyboard layout, pass its name to `loadkeys`:

```bash
loadkeys us
```

Optionally you can also change the current [console fonts](https://wiki.archlinux.org/title/Linux_console#Fonts):

```bash
setfont ter-132b
```

### 3.7 Connect to the Internet

A working [network connection](https://wiki.archlinux.org/title/Network_configuration) is required to install Arch.

Check network interfaces:

```bash
ip addr show
```

Unblock any hardware-locked wireless devices and check the status afterwards (if needed):

```bash
rfkill unblock all
rfkill
```

Connect via:

- **Ethernet:** plug in the cable (usually automatic)
- **Wi-Fi:** use [`iwd`](https://wiki.archlinux.org/title/Iwd) for managing wireless connections

```bash
iwctl
device list
station wlan0 scan
station wlan0 get-networks
station wlan0 connect <SSID>
station wlan0 show
exit
```

Replace `wlan0` if your interface name differs.

Verify connectivity:

```bash
ping ping.archlinux.org
```

### 3.8 Synchronize System Clock

Correct system time is required for:

- package signature verification
- TLS connections

Enable NTP and verify status:

```bash
timedatectl set-ntp true
timedatectl
```

The system clock should show: `System clock synchronized: yes`.

## 4. Disk Management

This section prepares the disk layout used by the system. From this point forward, **data loss is expected**. Double-check every command before proceeding.

### 4.1 Identify the Target Disk

Disks are exposed as [block devices](https://wiki.archlinux.org/title/Device_file#Block_device_names) such as:

- `/dev/sda` (SATA)
- `/dev/nvme0n1` (NVMe)
- `/dev/mmcblk0` (eMMC)

List information about available block devices:

```bash
lsblk
```

Or:

```bash
fdisk -l
```

Optionally shred the disk to remove any previous data:

```bash
shred -v -n1 /dev/nvme0n1
```

> _**Info:** always operate on the **disk**, not a partition (e.g. `/dev/nvme0n1`, **not** `/dev/nvme0n1p1`)._

### 4.2 Disk Layout

This is my **default [partition](https://wiki.archlinux.org/title/Partitioning) layout**, optimized for encrypted storage and hibernation. Feel free to adjust sizes as needed.

#### 4.2.1 Partition scheme (GPT, UEFI)

| Partition | Size  | Type                                                                                                                               | Purpose                            |
| --------- | ----- | ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| EFI       | 1 GiB | [EFI System](https://wiki.archlinux.org/title/EFI_system_partition)                                                                | UEFI firmware loads the bootloader |
| Boot      | 1 GiB | Linux filesystem                                                                                                                   | Kernel + initramfs (optional)      |
| LUKS      | Rest  | Linux [LVM](https://wiki.archlinux.org/title/LVM) on [LUKS](https://wiki.archlinux.org/title/Dm-crypt/Encrypting_an_entire_system) | Encrypted swap, root, home         |

#### 4.2.2 Logical layout (inside LUKS)

```text
Disk: /dev/nvme0n1
├─ nvme0n1p1 → EFI System Partition (FAT32, /boot/efi)
├─ nvme0n1p2 → Linux filesystem (ext4, /boot)
└─ nvme0n1p3 → LUKS encrypted container
    └─ Volume Group: vg
        ├─ swap → 16 GiB  (match RAM size if using hibernation)
        ├─ root → 64 GiB  (/)
        └─ home → rest    (/home)
```

### 4.3 Partition the Disk

This example uses [`fdisk`](https://wiki.archlinux.org/title/Fdisk). [Alternatives](https://wiki.archlinux.org/title/Partitioning#Partitioning_tools) such as `cfdisk`, `gdisk`, or `cgdisk` are also fine.

```bash
fdisk /dev/nvme0n1
```

Inside `fdisk`:

1. Optionally print the partition layout:

```text
p
```

2. Create a new empty GPT partition table:

```text
g
```

3. Create EFI System Partition (1 GiB):

```text
n
<Enter>
<Enter>
+1G
```

4. Change type to `EFI System`:

```text
t
1
```

5. Create boot partition (1 GiB):

```text
n
<Enter>
<Enter>
+1G
```

6. Change type to `Linux filesystem`:

```text
t
2
20
```

7. Create main LVM partition (rest of disk):

```text
n
<Enter>
<Enter>
<Enter>
```

8. Change type to `Linux LVM`:

```text
t
2
44
```

9. Print and verify table:

```text
p
v
```

10. Write changes and exit:

```text
w
```

Lastly, you can verify new layout:

```bash
fdisk -l /dev/nvme0n1
```

> _**Warning:** writing the partition table **permanently erases data**._

### 4.4 Encryption (LUKS) and Volume Logic (LVM)

_Optional but strongly recommended._

We are using [LVM on LUKS](https://wiki.archlinux.org/title/Dm-crypt/Encrypting_an_entire_system#LVM_on_LUKS). Alternatively you could use [LUKS on LVM](https://wiki.archlinux.org/title/Dm-crypt/Encrypting_an_entire_system#LUKS_on_LVM).

#### 4.4.1 Initialize [LUKS](https://wiki.archlinux.org/title/Dm-crypt/Encrypting_an_entire_system)

Encrypt the main partition and define a strong passphrase:

```bash
cryptsetup luksFormat /dev/nvme0n1p3
```

Open it and map it as `cryptlvm`:

```bash
cryptsetup open --type=luks /dev/nvme0n1p3 cryptlvm
```

#### 4.4.2 Create [LVM](https://wiki.archlinux.org/title/LVM) Structure

Now we carve up that encrypted space into logical _disks_.

Create physical volume:

```bash
pvcreate /dev/mapper/cryptlvm
```

Create volume group:

```bash
vgcreate vg /dev/mapper/cryptlvm
```

Create logical volumes:

```bash
lvcreate -L 16G vg -n swap
lvcreate -L 64G vg -n root
lvcreate -l 100%FREE vg -n home
```

Verify:

```bash
vgdisplay
lvdisplay
```

Volumes should now be located in `/dev/mapper/vg-*`. If not, make them available:

```bash
modprobe dm_mod
vgscan
vgchange -ay
```

### 4.5 Format the File Systems

Now we put file systems on our new volumes.

EFI system partition as [FAT32](https://wiki.archlinux.org/title/EFI_system_partition#Format_the_partition):

```bash
mkfs.fat -F32 /dev/nvme0n1p1
```

> _**Info:** only format EFI if it was created specifically for this install._

[Swap](https://wiki.archlinux.org/title/Swap):

```bash
mkswap /dev/mapper/vg-swap
```

Boot, root and home as [Ext4](https://wiki.archlinux.org/title/Ext4) file system:

```bash
mkfs.ext4 /dev/nvme0n1p2
mkfs.ext4 /dev/mapper/vg-root
mkfs.ext4 /dev/mapper/vg-home
```

### 4.6 Mount the File Systems

First [mount](https://wiki.archlinux.org/title/File_systems#Mount_a_file_system) root:

```bash
mount /dev/mapper/vg-root /mnt
```

Mount EFI and home:

```bash
mount --mkdir /dev/nvme0n1p2 /mnt/boot
mount --mkdir /dev/nvme0n1p1 /mnt/boot/efi
mount --mkdir /dev/mapper/vg-home /mnt/home
```

Enable swap:

```bash
swapon /dev/mapper/vg-swap
```

Verify:

```bash
lsblk
```

At this point, the system layout is complete and ready for installation.

## 5. System Installation

With disks mounted and encryption active, it is time to install the base system.

This section installs Arch Linux **into `/mnt`**, then transitions into the new system using `chroot`.

### 5.1 Install Base Packages

This initial package selection in [`pacstrap`](https://wiki.archlinux.org/title/Pacstrap) only needs to include what is required for the system to boot (`base`, `linux`, `linux-firmware`). All other software can be installed or in replaced post-installation.

Recommended package set:

```bash
pacstrap -K /mnt \
  base base-devel \
  linux linux-headers \
  linux-firmware \
  sudo \
  lvm2 cryptsetup \
  intel-ucode \
  networkmanager \
  vim nano \
  man-db man-pages texinfo
```

**Core system:**

- `base` → minimal Arch userland (shell, core utilities, file system tools)
- `base-devel` → build tools, required for AUR packages

**Kernel & firmware:**

- `linux` → mainline Arch Linux [kernel](https://wiki.archlinux.org/title/Kernel)
- `linux-headers` → headers needed for building kernel modules
- `linux-firmware` → binary [firmware](https://wiki.archlinux.org/title/Linux_firmware) for common hardware

**Privileges & administration:**

- `sudo` → run commands as another user (typically root) in a controlled way

**Storage & encryption:**

- `lvm2` → Logical Volume Manager, flexible disk layouts and snapshots
- `cryptsetup` → disk encryption (LUKS), required for encrypted root/home

**CPU microcode:**

- `intel-ucode` → CPU [microcode](https://wiki.archlinux.org/title/Microcode) updates for Intel processors (`amd-ucode` for AMD processors)

**Networking:**

- `networkmanager` → high-level network management (Wi-Fi, Ethernet, VPN)

**Editors:**

- `vim` → powerful modal text editor
- `nano` → simple, beginner-friendly terminal text editor

**Documentation:**

- `man-db` → manual page viewer (`man` command)
- `man-pages` → Linux kernel and C library manual pages
- `texinfo` → GNU documentation system (used by some `info` pages)

You can [install](https://wiki.archlinux.org/title/Help:Reading#Installation_of_packages) other packages after chrooted into the new system.

### 5.2 Generate File System Table

Generate [`fstab`](https://wiki.archlinux.org/title/Fstab) using [UUIDs](https://wiki.archlinux.org/title/Persistent_block_device_naming#by-uuid) so out installation knows where to find its partitions:

```bash
genfstab -U -p /mnt >> /mnt/etc/fstab
```

Verify and edit if needed:

```bash
vim /mnt/etc/fstab
```

### 5.3 Chroot into the New System

[Change root](https://wiki.archlinux.org/title/Chroot) into the installed system:

```bash
arch-chroot /mnt
```

From this point on, all commands run **inside your new Arch installation**.

### 5.4 Base System Configuration

#### 5.4.1 Time and Clock

Set [time zone](https://wiki.archlinux.org/title/System_time#Time_zone):

```bash
timedatectl set-timezone Europe/Ljubljana
```

Or:

```bash
ln -sf /usr/share/zoneinfo/Europe/Ljubljana /etc/localtime
```

Sync hardware clock:

```bash
hwclock --systohc
```

#### 5.4.2 Localization

Edit [locale](https://wiki.archlinux.org/title/Locale) definitions `/etc/locale.gen` and uncomment:

```text
en_US.UTF-8 UTF-8
...
en_DK.UTF-8 UTF-8
...
sl_SI.UTF-8 UTF-8
```

Generate locales:

```bash
locale-gen
```

Set system language in `/etc/locale.conf`:

```text
LANG=en_US.UTF-8
LANGUAGE=en_US:en:C:sl_SI
LC_TIME=en_DK.UTF-8
LC_COLLATE=C.UTF-8
```

Set keyboard layout in `/etc/vconsole.conf`:

```text
KEYMAP=us
```

#### 5.4.3 Network Configuration

Set hostname:

```bash
echo yourhostname > /etc/hostname
```

Optionally but recommended edit `/etc/hosts`:

```text
127.0.0.1   localhost
::1         localhost
127.0.1.1   yourhostname
```

Enable NetworkManager and configure it with CLI `nmcli` (or if you prefer TUI `nmtui` / GUI `network-manager-applet`):

```bash
systemctl enable NetworkManager
```

#### 5.4.4 Users and Privileges

Set root password:

```bash
passwd
```

Create a regular user and add it to [groups](https://wiki.archlinux.org/title/Users_and_groups#Group_list):

```bash
useradd -m -G wheel yourusername
passwd yourusername
```

Enable [sudo](https://wiki.archlinux.org/title/Sudo) for wheel group:

```bash
EDITOR=vim visudo
```

Uncomment:

```text
%wheel ALL=(ALL:ALL) ALL
```

Optionally enable several useful `sudo` [features](https://wiki.archlinux.org/title/Sudo#Tips_and_tricks):

- Reduce how often you need to re-enter your password
- Share sudo authentication across terminals
- Use the root password instead of the invoking user’s password
- Enable harmless (but entertaining) sudo insults
- Provide visual feedback when typing passwords

```text
Defaults timestamp_timeout=10
Defaults timestamp_type=ppid
Defaults rootpw
Defaults insults
Defaults pwfeedback
```

You can customize `sudo` via environment variables as well:

- Add terminal bell to the password prompt
- Colored password prompt

```bash
export SUDO_PROMPT=$'\a[sudo] password for %p: '
export SUDO_PROMPT="$(tput setaf 1 bold)Password:$(tput sgr0) "
```

### 5.5 Initramfs (Encrypted LVM)

Edit [mkinitcpio](https://wiki.archlinux.org/title/Mkinitcpio) configuration:

```bash
vim /etc/mkinitcpio.conf
```

Ensure HOOKS look like [this](https://wiki.archlinux.org/title/Dm-crypt/Encrypting_an_entire_system#Configuring_mkinitcpio_3) (order matters, add `sd-encrypt lvm2` between `block` and `filesystems`):

```text
HOOKS=(base systemd autodetect microcode modconf kms keyboard sd-vconsole block sd-encrypt lvm2 filesystems fsck)
```

`systemd` should be second, right after `base`, and must be before `autodetect`. Remove `udev` if it is present. This performs device detection and allows all the `sd-*` hooks to function.

Regenerate initramfs to include new modules:

```bash
mkinitcpio -P
```

Optionally enable [fallback initramfs geenration](https://wiki.archlinux.org/title/Mkinitcpio#Fallback_initramfs_generation) in `/etc/mkinitcpio.d/linux.preset`:

- Disable `PRESETS=('default')` and enable `PRESETS=('default' 'fallback')` instead
- Enable `fallback_image="/boot/initramfs-linux-fallback.img"`
- Enable `fallback_options="-S autodetect"`

Alternatively you can fallback to LTS kernel.

### 5.6 Bootloader (GRUB)

Install required packages:

```bash
pacman -S grub efibootmgr
```

Find the UUID of the encrypted partition:

```bash
blkid -s UUID -o value /dev/nvme0n1p3
```

Alternatively you can print the info about filesystem:

```bash
lsblk -f
```

Pick the partition which holds the LVM containing the root file system.

Set the [kernel parameters](https://wiki.archlinux.org/title/Dm-crypt/Encrypting_an_entire_system#Configuring_the_boot_loader_2) in `/etc/default/grub`, so that the initramfs can unlock the encrypted root partition:

```text
GRUB_CMDLINE_LINUX="... rd.luks.name=<UUID>=cryptlvm root=/dev/mapper/vg-root"
```

GRUB exposes two variables:

- `GRUB_CMDLINE_LINUX` → applied to all boot entries (including recovery)
- `GRUB_CMDLINE_LINUX_DEFAULT` → applied only to normal boot entries

Install [GRUB](https://wiki.archlinux.org/title/GRUB) to the EFI System Partition:

```bash
grub-install \
  --target=x86_64-efi \
  --efi-directory=/boot/efi \
  --bootloader-id=GRUB \
  --recheck
```

Generate GRUB configuration:

```bash
grub-mkconfig -o /boot/grub/grub.cfg
```

Optionally install GRUB locale for English messages:

```bash
mkdir -p /boot/grub/locale
cp /usr/share/locale/en\@quot/LC_MESSAGES/grub.mo /boot/grub/locale/en.mo
```

You can also add any other [tips and tricks](https://wiki.archlinux.org/title/GRUB/Tips_and_tricks) to the config. For example, configure GRUB to boot into last selected entry:

```text
GRUB_DEFAULT=saved
GRUB_SAVEDEFAULT=true
```

To hide the menu unless Shift key is held down do:

```text
GRUB_TIMEOUT=3
GRUB_TIMEOUT_STYLE=hidden
GRUB_FORCE_HIDDEN_MENU=true
```

Enable recovery and optionally [beep](https://gist.github.com/erus/d7f9f6f43744f94f0bd5b8487e057269) at start:

```text
#GRUB_DISABLE_RECOVERY=true
GRUB_INIT_TUNE="480 440 1"

## Star Wars Imperial Death March
#GRUB_INIT_TUNE="480 440 4 440 4 440 4 349 3 523 1 440 4 349 3 523 1 440 8 659 4 659 4 659 4 698 3 523 1 415 4 349 3 523 1 440 8"
```

#### 5.6.1 Enable Hibernation (Optional)

[Hibernation](https://wiki.archlinux.org/title/Power_management/Suspend_and_hibernate#Hibernation) requires:

- a swap volume large enough (≥ RAM)
- kernel `resume=` parameter
- `resume` hook in mkinitcpio

Find swap UUID:

```bash
blkid -s UUID -o value /dev/mapper/vg-swap
```

Add resume parameter to `/etc/default/grub`:

```text
GRUB_CMDLINE_LINUX="... resume=/dev/mapper/vg-swap"
```

Enable resume hook:

```bash
vim /etc/mkinitcpio.conf
```

Add `resume` hook after the `lvm2`. Ensure they are ordered as [follows](https://wiki.archlinux.org/title/Power_management/Suspend_and_hibernate#Configure_the_initramfs):

```text
HOOKS=(base systemd autodetect microcode modconf kms keyboard sd-vconsole block sd-encrypt lvm2 resume filesystems fsck)
```

Regenerate GRUB configuration and initramfs.

### 5.7 Inspect GPU

Check the PCI devices to verify the GPU type:

```bash
lspci | grep -E "VGA|3D|Display"
```

For Intel (or AMD) GPU:

```bash
pacman -S mesa mesa-utils
```

If you have Nvidia GPU:

```bash
pacman -S nvidia nvidia-utils
```

If you want hardware-accelerated video decoding, install the appropriate VA-API driver for your GPU.

Intel GPUs:

- Broadwell and newer (Gen8+): `pacman -S intel-media-driver`
- Intel GMA 4500 up to Coffee Lake: `pacman -S libva-mesa-driver`

AMD GPUs: `pacman -S libva-mesa-driver`

For Nvidia GPUs hardware video decoding is already provided by `nvidia-utils`.

### 5.8 Swap compression

Check whether [zswap](https://wiki.archlinux.org/title/Zswap), a kernel feature that provides a compressed RAM cache for swap pages, is enabled (it is usually enabled by default on Arch):

```bash
zgrep CONFIG_ZSWAP_DEFAULT_ON /proc/config.gz
```

You can toggle zswap at runtime by writing `1` (enable) or `0` (disable) to the kernel parameter:

```bash
echo 0 > /sys/module/zswap/parameters/enabled
```

> _**Warning:** zswap requires a traditional swap device (e.g. a swap partition or file) and acts as a compressed front-end to it._

As an alternative, you may use [zram](https://wiki.archlinux.org/title/Zram), which creates a compressed block device directly in RAM and can be used as swap without any backing storage. zram is often preferred on systems with encrypted swap or when avoiding disk I/O entirely.

### 5.9 Final Steps

Exit chroot:

```bash
exit
```

Unmount all partitions and stop swap:

```bash
umount -a
swapoff /dev/mapper/vg-swap
```

Close the encrypted volume and LVM:

```bash
vgchange -an
cryptsetup close cryptlvm
```

Reboot:

```bash
reboot
```

Remove the installation USB when prompted.

Verify partitioning:

```bash
lsblk -f
```

Check kernel parameters in:

```bash
cat /proc/cmdline
```

## 6. Post-Installation

At this point, Arch Linux is installed and booting. You now have a minimal, functional **base system**. Everything that follows is about stability, usability, and long-term maintainability.

This section focuses on **system-wide essentials**, not personal preferences.

### 6.1 Setup Pacman

Create a copy of [`pacman`](https://wiki.archlinux.org/title/Pacman) config file:

```bash
cp /etc/pacman.conf /etc/pacman.conf.bak
```

Edit the `/etc/pacman.conf` file:

```text
# Misc Options
#UseSyslog
Color
#NoProgressBar
CheckSpace
VerbosePkgLists
ParallelDownloads = 5
...
ILoveCandy
```

Enable multilib repository as well (required for Steam and Wine):

```text
[multilib]
Include = /etc/pacman.d/mirrorlist
```

And sync repositories:

```bash
pacman -Sy
```

Now populate keyring for package verification:

```bash
pacman-key --init
pacman-key --populate
```

This enables package signature verification, which is mandatory for secure installs.

#### 6.1.1 Pacman Hooks

Optionally, you can configure `pacman` [hooks](https://wiki.archlinux.org/title/Pacman#Hooks) in `/etc/pacman.d/hooks` to automate tasks after package operations. Useful hooks:

- Clearing the package cache – automatically remove old cached packages to save disk space
- Keeping a package list – maintain a record of installed packages for backups or system replication
- Updating the initramfs – ensure the initramfs is rebuilt automatically after kernel or microcode updates
- Updating GRUB – regenerate the GRUB configuration when kernels or boot-related packages are updated

### 6.2 Configure Package Mirrors

Packages are downloaded from [mirrors](https://wiki.archlinux.org/title/Mirrors) listed in `/etc/pacman.d/mirrorlist`. Optimizing mirrors improves download speed and reliability.

Optionally optimize mirrors using [`reflector`](https://wiki.archlinux.org/title/Reflector).

First backup the mirror list:

```bash
cp /etc/pacman.d/mirrorlist /etc/pacman.d/mirrorlist.bak
```

Then install and run [`reflector`](https://wiki.archlinux.org/title/Reflector) to rank mirrors:

```bash
pacman -S pacman-contrib reflector
reflector \
  --latest 10 \
  --protocol https \
  --sort rate \
  --save /etc/pacman.d/mirrorlist
```

Optionally limit to nearby countries:

```text
--country Slovenia,Austria,Germany
```

If you want to set up [automation](https://wiki.archlinux.org/title/Reflector#Automation), you can enable `reflector` service:

```bash
systemctl enable reflector.timer
```

And configure it in `/etc/xdg/reflector/reflector.conf`.

### 6.3 Install fonts

Installing [fonts](https://wiki.archlinux.org/title/Fonts) early avoids broken UI rendering and missing glyphs.

Install:

```bash
pacman -S \
  noto-fonts \
  noto-fonts-cjk \
  noto-fonts-emoji \
  noto-fonts-extra \
  ttf-jetbrains-mono \
  ttf-jetbrains-mono-nerd
```

### 6.4 Sound

[PipeWire](https://wiki.archlinux.org/title/PipeWire) is a multimedia framework. It can capture and playback bot audio and video. We will use it as a [sound system](https://wiki.archlinux.org/title/Sound_system). Install and enable it:

```bash
pacman -S \
  sof-firmware \
  alsa-utils \
  alsa-plugins \
  pipewire \
  pipewire-alsa \
  pipewire-pulse \
  pipewire-jack \
  wireplumber
systemctl --user enable pipewire pipewire-pulse wireplumber
```

If you need a GUI, use `qpwgraph`.

### 6.5 Bluetooth

Provide [Bluetooth](https://wiki.archlinux.org/title/Bluetooth) audio and device support. Install and enable it:

```bash
pacman -S bluez bluez-utils
systemctl enable bluetooth
```

If you need a TUI use `bluetui`, or if you preffer GUI use [`blueman`](https://wiki.archlinux.org/title/Blueman).

### 6.6 Printing

[CUPS](https://wiki.archlinux.org/title/CUPS) provides local and network printing. Install and enable it:

```bash
pacman -S cups cups-filters cups-pdf
systemctl enable cups.service
```

If you need a GUI, use `system-config-printer`.

### 6.7 Power Management

Improve battary usage with [TLP](https://wiki.archlinux.org/title/TLP), utility that basically does kernel settings tweaking that improve [power consumption](https://wiki.archlinux.org/title/Power_management).

Install it:

```bash
pacman -S tlp tlp-rdw
```

Enable required services:

```bash
systemctl enable tlp

systemctl enable NetworkManager-dispatcher.service
systemctl mask systemd-rfkill.service
systemctl mask systemd-rfkill.socket
```

If you need a TUI, use `tlpui`.

### 6.8 Firewall

A basic [firewall](https://wiki.archlinux.org/title/Uncomplicated_Firewall) prevents unwanted incoming connections. Install and enable it:

```bash
pacman -S ufw
systemctl enable ufw
ufw default deny incoming
ufw default allow outgoing
ufw enable
ufw status verbose
```

Optionally follow these [tips and tricks](https://wiki.archlinux.org/title/Uncomplicated_Firewall#Tips_and_tricks) to disable some not needed features.

If you need a GUI, use `gufw`.

### 6.9 SSD Optimization

Enable periodical [TRIM](https://wiki.archlinux.org/title/Solid_state_drive#TRIM) to maintain SSD performance.

First open the LUKS device. If already opened, refresh it:

```bash
cryptsetup --allow-discards --persistent open /dev/nvme0n1p3 cryptlvm
cryptsetup --allow-discards --persistent refresh cryptlvm
```

Verify changes to LUKS header:

```bash
cryptsetup luksDump /dev/nvme0n1p3 | grep Flags
```

To enable TRIM run:

```bash
systemctl enable fstrim.timer
```

And to run it manually:

```bash
fstrim -av
```

You can also monitor encryption performance with:

```bash
cryptsetup benchmark
```

### 6.10 LUKS Keyfile

Relevant if you decided to have encrypted boot partition. While GRUB asks for a passphrase to unlock the LUKS encrypted partition, the partition unlock is not passed on to the initramfs. You can [avoid this](https://wiki.archlinux.org/title/Dm-crypt/Encrypting_an_entire_system#Avoiding_having_to_enter_the_passphrase_twice) by creating a keyfile and adding it as LUKS key ([alternative](https://wiki.archlinux.org/title/GRUB/Tips_and_tricks#Decrypt_LUKS_protected_disk_with_the_TPM)):

```bash
dd bs=512 count=4 if=/dev/random iflag=fullblock | install -m 0600 /dev/stdin /etc/cryptsetup-keys.d/cryptlvm.key
cryptsetup -v luksAddKey /dev/nvme0n1p3 /etc/cryptsetup-keys.d/cryptlvm.key
```

Add the keyfile to the initramfs image (`/etc/mkinitcpio.conf`):

```text
FILES=(/etc/cryptsetup-keys.d/cryptlvm.key)
```

Regenerate the initramfs. When using the default [`sd-encrypt`](https://wiki.archlinux.org/title/Dm-crypt/System_configuration#Using_systemd-cryptsetup-generator) hook, `/etc/cryptsetup-keys.d/cryptlvm.key` will be used by default, so no additional kernel parameters (`rd.luks.key`) need to be set.

### 6.11 Sleep then Hibernate

Before enabling sleep-then-hibernate, test plain hibernate:

```bash
systemctl hibernate
```

Enable suspend-then-hibernate in `/etc/systemd/sleep.conf`:

```text
[Sleep]
AllowSuspend=yes
AllowHibernation=yes
AllowSuspendThenHibernate=yes
HibernateDelaySec=60min
```

Test it:

```bash
systemctl suspend-then-hibernate
```

Verify if it works by checking the logs after resume:

```bash
journalctl -b | grep -i hibernate
```

Optionally change lid close action in `/etc/systemd/logind.conf`:

```text
HandleLidSwitch=suspend-then-hibernate
```

And restart the service:

```bash
systemctl restart systemd-logind.service
```

### 6.12 S.M.A.R.T. Disk Monitoring

[S.M.A.R.T.](https://wiki.archlinux.org/title/S.M.A.R.T.#GUI_applications) is built into storage devices through which devices monitor, store, and analyze the health of their operation.

Install and enable `smartmontools`:

```bash
pacman -S smartmontools
systemctl enable smartd
```

Optionally you could check the drive health:

```bash
smartctl -a /dev/nvme0n1
```

### 6.13 Graphical Boot

A nice-to-have enhancement is a graphical boot splash. You can add it to the normal boot entries while increasing the log level to display warnings:

```text
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash loglevel=3"
```

Add `plymouth` to the `HOOKS` array `/etc/mkinitcpio.conf`:

```text
HOOKS=(base systemd autodetect microcode modconf kms keyboard sd-vconsole block plymouth sd-encrypt lvm2 resume filesystems fsck)
```

To enable it, install [`playmouth`](https://wiki.archlinux.org/title/Plymouth), enable its services, and choose a theme, which can be customized in `/usr/share/plymouth/themes/<theme>/`:

```bash
pacman -S plymouth
plymouth-set-default-theme -l
plymouth-set-default-theme -R details # or tribar
```

Finally, rebuild the initramfs and regenerate the GRUB configuration for the changes to take effect.

### 6.14 AUR Helper

[AUR](https://wiki.archlinux.org/title/Arch_User_Repository) helpers simplify building community packages.

First nstall `git` (if not yet installed):

```bash
pacman -S git
```

Then install AUR helper:

```bash
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
rm -rf ~/yay
```

### 6.15 Zsh

[Zsh](https://wiki.archlinux.org/title/Zsh) is a powerful shell that functions both as an interactive shell and as a scripting language interpreter.

Before starting, check which shell you are currently using:

```bash
echo $SHELL
```

Install Zsh:

```bash
pacman -S zsh
```

After installation, start it manually:

```bash
zsh
```

On first launch, Zsh may display the `zsh-newuser-install` configuration wizard, which guides you through a basic setup. If the wizard does not appear automatically, you can invoke it manually:

```bash
autoload -Uz zsh-newuser-install
zsh-newuser-install -f
```

Next, [change your default shell](https://wiki.archlinux.org/title/Command-line_shell#Changing_your_default_shell) to `/usr/bin/zsh`:

```bash
chsh -l
chsh -s /usr/bin/zsh
```

Log out and log back in for the change to take effect.

For additional completion definitions beyond the defaults, you may also want to install the `zsh-completions` package. This can also be done using plugins.

## 7. Hardware Specifics

This guide assumes the system is running on a [**Lenovo Thinkpad X1 Carbon (Gen 7)**](<https://wiki.archlinux.org/title/Lenovo_ThinkPad_X1_Carbon_(Gen_7)>). While Arch Linux works well out of the box, a few model-specific adjustments improve power management, firmware support, and authentication features.

### 7.1 Sleep State

The BIOS provides two sleep modes, configurable under `Config → Power → Sleep State`. This setting controls how the system behaves during suspend and affects wake-up latency and power consumption.

The **Linux** option uses the traditional **S3 suspend-to-RAM** state, where most hardware is powered off while memory remains active. This mode generally offers lower power usage during suspend but slower resume times.

The **Windows** option enables **Modern Standby (s2idle)**, which is fully supported on Linux. It provides faster suspend and resume at the cost of slightly higher power consumption while suspended. For this system, the Windows option is recommended due to better compatibility with modern power management.

### 7.2 BIOS Power Optimization

For thudnerbolt assist mode navigate to: `Config > Thunderbolt → BIOS Assist Mode` and set this option to Enabled. When disabled, power usage appears to be significantly higher because of a substantial number of CPU wakeups in s2idle.

### 7.3 Fingerprint sensor

The ThinkPad X1 Carbon Gen 7 uses a Synaptics Prometheus fingerprint reader. Official Linux firmware is available via [`fwupd`](https://wiki.archlinux.org/title/Fwupd). Install and enable firmware update tooling:

```bash
pacman -S fwupd
systemctl enable fwupd.service
```

Refresh and apply updates:

```bash
fwupdmgr refresh
fwupdmgr get-updates
fwupdmgr update
```

You should see update similar to:

```text
Prometheus Fingerprint Reader Device Update
New version: 10.01.3158804
Supports Linux systems
```

Optionally enable fingerprint authentication. To use the sensor for login or `sudo`, install and configure [`fprint`](https://wiki.archlinux.org/title/Fprint):

```bash
pacman -S fprintd
fprintd-enroll
```

### 7.4 Facial Authentication

This model includes an infrared (IR) camera, intended for Windows Hello, which can also be used on Linux. Ensure the privacy shutter is open.

List available video devices:

```bash
pacman -S v4l-utils
v4l2-ctl --list-devices
```

The IR camera should appear as a separate device. The IR emitter can be toggled using [`chicony-ir-toggle`](https://github.com/PetePriority/chicony-ir-toggle).

Optionally you can use facial recognition login. IR camera can be sued with [`howdy`](https://wiki.archlinux.org/title/Howdy).

> _**Warning:** facial authentication is convenience-oriented and should not replace strong passwords or disk encryption._

## 8. Closing Notes

At this point, the system is fully installed, configured, and stable. Everything that follows is no longer part of installation but of **personal system design**.

Rather than extending this document indefinitely, the remaining topics are split into focused companion guides. Each one describes a specific layer of the system, allowing changes without rewriting the installation process itself.

These documents are optional, but together they describe the default environment this system is built around.

For further reading:

- [Initial System Configuration and Layout](./docs/SYSTEM.md)
- [Graphical User Interface Setup](./docs/GUI.md)
- [Essential Applications](./docs/APPS.md)
- [Nix and Development Environments](./docs/NIX.md)
