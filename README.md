# NOVA OS

NOVA OS is an experimental Debian-based operating system with a custom desktop that combines a clean, macOS-inspired dock and layout with familiar desktop workflows.

## Current build

The project targets Debian 13 (Trixie) on amd64 and produces a bootable live ISO with the Debian live installer. The desktop uses XFCE, a NOVA visual theme, a top system panel, and a Plank dock with icon magnification.

## Desktop design

- Custom NOVA dark-violet wallpaper and visual identity.
- Arc-Dark GTK and window theme with Papirus-Dark icons.
- Top panel with NOVA application menu, open-window list, system tray and clock.
- Bottom Plank dock with magnification and application launchers.
- Four virtual workspaces and desktop compositing where supported.

The interface is inspired by selected macOS design ideas, but it is an original Linux desktop configuration. It is not macOS and does not contain Apple's proprietary components.

## Windows application support

Wine and its executable integration are included. The file manager is configured to offer Windows `.exe` and `.msi` files to Wine.

Compatibility is not universal: some applications, games, anti-cheat systems, DRM, drivers and 32-bit programs may not work. Wine is a compatibility layer, not a complete Windows installation.

## Build with GitHub Actions

1. Open the **Actions** tab.
2. Select **Build NOVA OS ISO**.
3. Choose **Run workflow**.
4. When the run succeeds, open its summary and download the `nova-os-iso-amd64` artifact.

The workflow keeps the ISO artifact for seven days.

## Safe testing

Start by testing the ISO in a virtual machine. For a real computer, booting from USB in live mode is a good next test. Do not select the installer or change partitions until important files are backed up and you are certain which disk is the target.

## Build locally

Use a Debian-based build machine with enough free disk space. From the repository directory:

```bash
sudo apt update
sudo apt install -y live-build
chmod +x auto/config
chmod +x config/includes.chroot/usr/local/bin/nova-run-exe
sudo lb config
sudo lb build
```

The generated ISO is placed in the repository root.

## Project status

NOVA OS is an experimental project. A successful GitHub Actions run confirms that an ISO was generated, but it does not replace testing the image in a virtual machine and on supported hardware.

## License

Original NOVA OS configuration and assets are provided under the MIT License. Debian and included third-party software retain their own licenses.
