# Kubuntu 26.04 Alt+F4 Smart Shutdown Dialog

A native shutdown and logout dialog for Kubuntu (KDE Plasma 6) written in Rust (`eframe`/`egui`, `resvg`, `zbus`), designed to match KDE Breeze and triggered via `Alt + F4`.

> **Note on Development (Vibecoding):** This program was developed using Vibecoding (AI-assisted development). The codebase was AI-generated and subsequently subjected to a structured review, hardened, and tested via unit tests and live testing. However, use of this program is at your own risk; before deploying it on production systems, you should review the code at your own discretion.

---

## Features

- **Context-Aware `Alt + F4` Behavior**:
  - **Active application window:** `Alt + F4` closes the window as usual.
  - **Active desktop (or all windows minimized/closed):** `Alt + F4` opens the shutdown dialog.
- **KDE Breeze Interface**:
  - Seven action tiles featuring KDE Breeze system icons:
    - **Shut Down** (`H` / `Enter`)
    - **Restart** (`N`)
    - **Sleep** (`E`)
    - **Hibernate** (`R`)
    - **Log Out** (`A`)
    - **Lock** (`S`)
    - **Switch User** (`B`)
    *(Note: Single-key shortcuts correspond to the German UI labels.)*
  - **Dynamic Descriptions**: Displays a brief description of the currently hovered or focused action.
  - **Full Keyboard Navigation**: Navigate using Arrow keys and `Tab`/`Shift+Tab`, trigger actions directly via shortcut keys (`H`, `N`, `E`, `R`, `A`, `S`, `B`), confirm with `Enter`/`Space`, and cancel with `Esc`.
  - **Automatic Dark / Light Theme**: Reads `~/.config/kdeglobals` and adapts the color palette and SVG icons to KDE Breeze Dark or Light.
- **Native Rust Binary & D-Bus Integration**:
  - On-demand activation via the session bus (`org.kubuntu.ShutdownDialog` at `/Dialog`) with direct system and session D-Bus calls using `zbus`—no Python or PyQt runtime dependencies required.

---

## Building and Installation

### Prerequisites (Building from Source)

- Rust toolchain (`cargo` / `rustc` >= 1.95)

### Build and Install from Source

```bash
git clone https://github.com/Sammywithh/kubuntu-altf4-shutdown.git
cd kubuntu-altf4-shutdown
./install.sh
```

When `Cargo.toml` is present, `./install.sh` compiles the release binary reproducibly from source (`cargo build --release --locked`). If `./install.sh` is run from an extracted Linux release archive without `Cargo.toml`, it installs the included precompiled binary instead.

What the installer does:
1. Installs the binary to `~/.local/bin/kubuntu-shutdown-dialog` (`0755`).
2. Generates the D-Bus service file and desktop entry from templates (`0644`).
3. Installs the KWin 6 script for context-aware `Alt + F4` detection.
4. Configures the KWin plugin and binds the `Alt + F4` shortcut.

---

## Testing and CLI Options

Build and launch the dialog directly from the repository directory:

```bash
./test_dialog.sh
```

Available CLI options for `kubuntu-shutdown-dialog`:
- `--native`: Opens the official KDE Plasma 6 logout dialog directly.
- `--daemon`: Starts the D-Bus background service without opening a window.
- `--no-dbus`: Opens the dialog without D-Bus registration.
- `-h`, `--help`: Displays help information.
- `-V`, `--version`: Displays the version number.

---

## Uninstallation

```bash
./uninstall.sh
```

Restores KWin's default `Alt + F4` shortcut and removes all installed user files.

---

## License and Third-Party Assets

This project is licensed under the **GNU General Public License v3.0 or later (`GPL-3.0-or-later`)**.

The fallback SVG graphics embedded in `src/icons.rs` are sourced from the **KDE Breeze Icon Theme** (`breeze-icons`, KDE Community) and are licensed under the **GNU Lesser General Public License v3.0 or later (`LGPL-3.0-or-later`)**, which is compatible with `GPL-3.0-or-later`.
