<img src="docs/readme/icon.svg" width="96" height="96" alt="">

# Stillo Drivers

Finds the hardware, recommends and installs the drivers it needs (Manjaro's mhwd where it exists, Stillo's own rules on Arch, Ubuntu Drivers on Ubuntu and Debian's driver and firmware packages on Debian) and keeps kernel modules in step with every installed kernel through a package manager hook. Its page is Settings > Drivers. If a new graphics driver leaves the screen black, `sudo stillo-drivers undo` from a text console goes back.

![Settings > Drivers](docs/readme/st-drivers.webp)

## Install

Add Stillo's signed package repository once ([steps on stillo.org](https://stillo.org/packages.html)), then install the package. On Arch Linux or Manjaro:

    sudo pacman -S stillo-drivers

On Ubuntu 24.04, Ubuntu 26.04 or Debian 13 (64-bit PCs):

    sudo apt install stillo-drivers

[Stillo Linux](https://github.com/0xhashit/stillo-linux) comes with it.

## Build from source

    meson setup build && meson install -C build
    makepkg -fi

How it decides: [docs/DRIVERS.md](docs/DRIVERS.md).

## License

Apache-2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE).

Part of [Stillo](https://github.com/0xhashit/stillo-desktop). The sources sit at `data/drivers`, the same path as in the full Stillo tree, so `stillo-linux/tools/assemble-tree` can lay every repository back into one tree.
