# TKG Arch Linux Kernel

Build [Linux TKG](https://github.com/Frogging-Family/linux-tkg) Arch Linux kernel packages (`.pkg.tar.zst`) with GitHub Actions.

## Build a package

1. Open the **Actions** tab and choose **Build Linux TKG for Arch**.
2. Select **Run workflow**. Leave `kernel_series` blank to use the latest stable series supported by Linux TKG, or enter a series such as `6.12`.
3. When the run finishes, download the `linux-tkg-arch-packages` artifact. It contains the kernel and headers packages.

The build uses Linux TKG's GCC and scheduler defaults, targets generic x86-64 CPUs for compatibility, and does not install the kernel on any machine. Keep a known-working kernel installed before trying a new one. Install a downloaded package with `sudo pacman -U ./package-name.pkg.tar.zst`.

Builds run on GitHub-hosted Ubuntu runners using an Arch Linux container. A full kernel build needs substantial disk space and can take several hours.
