# NOVA OS

NOVA OS is an experimental, Debian-based live operating system with a Windows-inspired desktop experience.

## Current stage

This repository contains the first bootable ISO build configuration. The initial image is a **live system**: it boots from USB without installing to the internal drive. A graphical installer will be a later milestone.

### Planned features
- XFCE desktop with NOVA OS branding
- Start-style application menu and taskbar
- File manager and common desktop utilities
- Wine compatibility layer for many Windows `.exe` applications
- Reproducible ISO builds through GitHub Actions

### Windows application compatibility

Wine can run many Windows applications, but it is not a copy of Windows and does not guarantee that every `.exe` will work. Some drivers, anti-cheat systems, DRM-protected software and games may not be compatible.

## Build locally

On a Debian-based build machine:

```bash
sudo apt update
sudo apt install -y live-build
sudo lb config
sudo lb build
```

The generated ISO is placed in the repository root as `live-image-amd64.hybrid.iso`.

## Build with GitHub Actions

Open **Actions → Build NOVA OS ISO → Run workflow**. When the run finishes, download the `nova-os-iso` artifact.

## Testing

First boot the ISO in a virtual machine. Only after checking that it boots and the desktop works should you try it on a USB drive. Back up important files before changing boot settings or installing any operating system.

## License

Project configuration and original NOVA OS assets are provided under the MIT License. Debian and included third-party software retain their own licenses.
