<img src="docs/readme/icon.svg" width="96" height="96" alt="">

# Stillo Drivers

Finds the hardware, recommends and installs the drivers it needs (Manjaro's mhwd where it exists, Stillo's own rules elsewhere) and keeps kernel modules in step with every installed kernel through a pacman hook. Its page is Settings > Drivers in the Stillo desktop; `sudo stillo-drivers undo` from a text console goes back when a new graphics driver leaves the screen black.

![Settings > Drivers](docs/readme/st-drivers.webp)

## Build and install

    meson setup build && meson install -C build
    makepkg -fi        # Arch and Manjaro: the stillo-drivers package

How it decides: [docs/DRIVERS.md](docs/DRIVERS.md).

Part of [Stillo](https://github.com/0xhashit/stillo-desktop). The sources sit at `data/drivers`, the same path as in the desktop tree.
