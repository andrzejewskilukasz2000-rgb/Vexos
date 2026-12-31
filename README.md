# NOVA OS

NOVA OS is an experimental, Debian-based operating system with a modern desktop inspired by the usability of Windows.

## First milestone

The project is currently building an **amd64 bootable live ISO** based on Debian 13 (Trixie). It includes an XFCE desktop, a NOVA wallpaper and dark visual theme, everyday desktop tools, and Wine for running many Windows programs.

This first milestone is a live image with the Debian live installer. It is not a Windows clone and does not contain Microsoft's proprietary code.

## Windows application support

Wine and its executable integration are included. The file manager is configured to offer Windows `.exe` and `.msi` files to Wine.

Compatibility is not universal: some applications, games, anti-cheat systems, DRM, drivers and 32-bit programs may not work. Wine is a compatibility layer, not a complete Windows installation.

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

The generated ISO is placed in the repository root. The exact filename includes the selected architecture and image type.

## Build with GitHub Actions

1. Open the **Actions** tab.
2. Select **Build NOVA OS ISO**.
3. Choose **Run workflow**.
4. When the run succeeds, open its summary and download the `nova-os-iso-amd64` artifact.

The workflow keeps the ISO artifact for seven days.

## Safe testing

Start by testing the ISO in a virtual machine. For a real computer, booting from USB in live mode is a good next test. Do not select the installer or change partitions until you have backed up important files and are sure which disk is the target.

## Project status

The desktop is being styled with a macOS-inspired layout: a top system panel, a bottom Plank dock with icon magnification, dark window styling and NOVA branding. It is an original Linux desktop configuration, not Apple's macOS and does not include Apple proprietary components.\n\nThe repository contains the first ISO build setup. A successful GitHub Actions run is still required before an ISO can be called ready to test.

## License

Original NOVA OS configuration and assets are provided under the MIT License. Debian and included third-party software retain their own licenses.
