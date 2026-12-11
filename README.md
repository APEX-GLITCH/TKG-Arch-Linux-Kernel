# TKG Arch Linux Kernel

Build [Linux TKG](https://github.com/Frogging-Family/linux-tkg) Arch Linux kernel packages (`.pkg.tar.zst`) with GitHub Actions, using the Project C PDS scheduler.

## Build a package

1. Open the **Actions** tab and choose **Build Linux TKG for Arch**.
2. Select **Run workflow** and choose a kernel series. The options are the currently maintained upstream TKG series with a Project C patchset: `7.3`, `6.18`, `6.12`, `6.6`, `6.1`, `5.15`, and `5.10`. The default is `7.3`.
3. When the run finishes, download the `linux-tkg-pds-arch-packages` artifact. It contains the kernel and headers packages.

The build uses GCC and PDS, targets generic x86-64 CPUs for compatibility, and does not install the kernel on any machine. Keep a known-working kernel installed before trying a new one. Install a downloaded package with `sudo pacman -U ./package-name.pkg.tar.zst`.

Builds run on GitHub-hosted Ubuntu runners using an Arch Linux container. A full kernel build needs substantial disk space and can take several hours.
