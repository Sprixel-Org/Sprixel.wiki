# Sprixel

Sprixel is a pixel-art and animation editor written in Rust. It draws its own interface into a software framebuffer instead of using a widget toolkit, so it starts quickly and looks the same on every desktop.

Website: [sprixel.org](https://sprixel.org/), with downloads, the changelog, blog and documentation.

Current version: **0.4.2**. Release notes are on the [releases page](https://github.com/Sprixel-Org/Sprixel/releases).

## Get Sprixel

- **Downloads:** Linux tarball, Linux AppImage and a Windows portable `.exe` are attached to each [release](https://github.com/Sprixel-Org/Sprixel/releases).
- **Build from source:** install a current stable [Rust toolchain](https://rustup.rs), then run `cargo run --release` from the project folder, or `cargo run --release -- art.png` to open a file.
- **Install on Linux:** `make` followed by `sudo make install` (the prefix defaults to `/usr`).

## What it does

- **Drawing:** pencil, brush, shading, fill, shapes, text and more, with pixel-perfect and mirror options.
- **Colour:** an HSV, HSL and wheel colour picker with sliders, a palette with import and export for GIMP and Lospec files, colour history, Replace Colour, adjustments and grayscale.
- **Selections:** rectangular, elliptical, lasso and magic wand selections, with feathering, scaling, rotation, free transform and perspective.
- **Layers and frames:** layers with opacity, locking and alignment; several animations per sprite; onion skinning; and an advanced timeline.
- **Files:** native `.sprixel` projects, PNG and Aseprite import, PNG and GIF export, and sprite sheets with JSON metadata.

The full feature list is in the [README](https://github.com/Sprixel-Org/Sprixel/blob/main/README.md), and planned work is tracked in [TODO.md](https://github.com/Sprixel-Org/Sprixel/blob/main/TODO.md).

## Contributing

Bug reports and feature requests go on the [issue tracker](https://github.com/Sprixel-Org/Sprixel/issues). Before a change is merged, `cargo fmt --check`, `cargo clippy --release --locked --all-targets -- -D warnings` and `cargo test --release --locked` should all pass.

Sprixel is clean-room: do not copy code, art, icons, palettes or text from other editors.

## Licence

Sprixel is licensed under the GPL-3.0. See [LICENSE](https://github.com/Sprixel-Org/Sprixel/blob/main/LICENSE).
