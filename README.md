# StazOS

A desktop operating system from Staz Labs. It has the KDE Plasma desktop and the
packages of Arch Linux, and it runs on [Ranix](https://github.com/RasifoX/ranix),
our own kernel.

**[Download StazOS](https://github.com/stazlabs/stazos/releases/latest)**

StazOS 0.1 is experimental. Do not keep the only copy of anything on it.

## Install

You need a USB stick or a disk of 16 GB or more. **Everything on it is erased.**

    zstd -dc stazos-0.1.img.zst | sudo dd of=/dev/sdX bs=4M conv=fsync status=progress

Put the name of your stick in place of `/dev/sdX` (`lsblk` shows it). Then turn
Secure Boot off, and start the computer from the stick. BIOS and UEFI both work.

The user is `staz`, the password `staz`. Change it first: `passwd`.

## Good to know

- NVIDIA cards, GTX 16 and later: "Set up NVIDIA card" in the menu.
- Windows programs: `chmod +x program.exe`, then `./program.exe`. Not all of them run.
- Packages: `sudo pacman -Syu`, then `sudo pacman -S NAME`.
- It was tried in virtual machines and on one laptop, an HP Victus 16. What was
  tried and what does not work yet is on the release page.

## Licences

Every package keeps its own licence; the sources are attached to the release.
The kernel is under the EUPL-1.2. Staz Sans, Staz Mono and Staz Symbols are not
free software: their licence is in the image, in `/usr/share/licenses/staz/LICENSE`.
To make and share a changed version, start from `stazos-0.1-plain.img.zst`, which
is the same system without them.

Something does not work? Tell us in the [kernel repository](https://github.com/RasifoX/ranix/issues).
