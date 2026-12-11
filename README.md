# TKG Arch Linux Kernel

Build [Linux TKG](https://github.com/Frogging-Family/linux-tkg) Arch Linux kernel packages (`.pkg.tar.zst`) with GitHub Actions.

## Build a package

1. Open the **Actions** tab and choose **Build Linux TKG for Arch**.
2. Select **Run workflow** and choose a supported series. The default is `7.3`.
3. When the run finishes, download the `linux-tkg-pds-arch-packages` artifact. It contains the kernel and headers packages.

The build uses Project C's PDS scheduler, GCC, and generic x86-64 optimization. It disables miscellaneous additions and MGLRU for a simpler PDS build, and does not install the kernel on any machine. Keep a known-working kernel installed before trying a new one. Install downloaded packages with `sudo pacman -U ./package-name.pkg.tar.zst`.

Builds run on GitHub-hosted Ubuntu runners using an Arch Linux container. A full kernel build needs substantial disk space and can take several hours.
