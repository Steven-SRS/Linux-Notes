# SRS's Linux Setup Blueprint

## 1. Install CachyOS

- Download CachyOS ISO file

### ISO Image Writer

- Windows use Rufus
- Linux use KDE-ISO-Image-Writer

### Desktop Environment

- KDE Plasma

## 2. Essential Programs

### First Installs

- Flatpak (Pacman)
- Zen Browser (Flatpak)
- Ghostty (Pacman)
- Neovim (Pacman) Herdr (Curl) GParted (Pacman)

### Secondary Installs

- Discord
- Steam

### Necessities

#### Clipboard Install on KDE Plasma

<!-- Wayland Clipboard -->
- sudo pacman -S wl-clipboard

#### Install AUR helper

- git clone https://aur.archlinux.org/paru.git 
- cd paru
- makepkg -si

#### Open-logi for MX Master 4 mouse

- paru -S openlogi 
- Choose openlogi-bin version

#### KWin Scripts

- Dynamic Workspace

#### Session Management

- Session Restore turn off

## 3. Change System Settings

### Keymaps

#### Application

- Open Zen Browser (**SUPER + b**)
- Open Ghostty (**SUPER + t**)
- Lock Screen (**SUPER + SHIFT + l**)

#### Window Management

- Close Window (**SUPER + c**)
- Disable Active Input Capture (Disable)
- Maximize Window (**SUPER + .**)
- Minimize Window (**SUPER + ,**)
- Switch to Desktop 1-6 (**SUPER + 1\|2\|3\|4\|5\|6**)
- Window to Desktop 1-6 (**SUPER + SHIFT + 1\|2\|3\|4\|5\|6**)

## 4. System Appearance

### Global Theme

### Wallpaper

Path = ~/Documents/Linux-Notes/wallpaper/wall1.png

### Panel Config

- Panel Position: Top
- Panel Alignment: Centre
- Panel Floating: Disabled

#### Panel Widgets

- Minimal Desktop Indicator
- Themal Monitor (CPU, GPU)
- Catwalk
- Digital Clock
- Apdatifier
- System Tray (Always Show Battery)
- KDE Control Station (Theme: Control Center)

## 5. Mounting Second Nvme Drive and Creating a mount target

1. Get the UUID of the target drive
```
blkid -s UUID -o value /dev/nvme*n*p*
```

2. Make directory for the target mount directory
```
sudo mkdir -p /mnt/drive2/
```

3. Verify the directory is made
```
ls -ld /mnt/drive2/
```
4. Edit /etc/fstab to include the new mount directory as the target drive
```
SUDO_EDITOR=nvim sudoedit /etc/fstab
```

5. Add in the last line of fstab ⬇️
```
UUID="Target_UUID" /mnt/drive2    btrfs   defaults,nofail,compress=zstd 0 0
```

6. Mount all
```
sudo mount -a
```

7. Testing
```
cd /mnt/drive2/
```

## 6. Miscelanious Fixes

### Aula F75 Max Fn keys flipped fix

#### Testing

- echo 2 | sudo tee /sys/module/hid_apple/parameters/fnmode

#### Permanent Fix

- echo "options hid_apple fnmode=2" | sudo tee /etc/modprobe.d/hid_apple.conf
- sudo mkinitcpio -P

### Lofree Flow Lite Fn keys flipped fix

#### Testing

- echo 2 \| sudo tee /sys/module/hid_apple/parameters/fnmode

#### Permanent Fix

- echo "options hid_apple fnmode=2" \| sudo tee /etc/modprobe.d/20_lofree_fn_mode_fix.conf

#### Overwrite fish fastfetch

- cd ~/.config/fish/fish.config
