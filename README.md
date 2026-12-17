# TKG Arch Linux Kernel

Build [Linux TKG](https://github.com/Frogging-Family/linux-tkg) Arch Linux kernel packages (`.pkg.tar.zst`) with GitHub Actions. Each run clones a fresh copy of the upstream TKG `master` branch.

## Build a package

1. Open the **Actions** tab and choose **Build Linux TKG for Arch**.
2. Select **Run workflow** and choose a supported series. The default is `7.4`.
3. When the run finishes, download the `linux-tkg-arch-packages` artifact. It contains the kernel and headers packages.

The build uses EEVDF for Linux 7.4 because the current upstream TKG tree does not include a Project C/PDS patch for that series. Other selectable series use PDS. Compatible TKG additions are enabled; MGLRU remains disabled because the current upstream 7.4 patchset does not include its patch. Builds use GCC and generic x86-64 optimization, and do not install the kernel automatically. Keep a known-working kernel installed before trying a new one. Install downloaded packages with `sudo pacman -U ./package-name.pkg.tar.zst`.

Builds run on GitHub-hosted Ubuntu runners using an Arch Linux container. A full kernel build needs substantial disk space and can take several hours.
