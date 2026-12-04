# Majelinux

**Native Rust Launcher for Majestic RP on Linux.**

[English](README.md) · [Русский](README.ru.md)

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](LICENSE)
[![Platform: Linux](https://img.shields.io/badge/platform-Linux-informational.svg?style=flat-square&logo=linux&logoColor=white)](#requirements)
[![Rust 1.85+](https://img.shields.io/badge/rust-1.85%2B-orange.svg?style=flat-square&logo=rust)](https://www.rust-lang.org/)
[![Last commit](https://img.shields.io/github/last-commit/redyabigboss/Majelinux?style=flat-square)](https://github.com/redyabigboss/Majelinux/commits/main)
[![Release](https://img.shields.io/github/v/release/redyabigboss/Majelinux?style=flat-square)](https://github.com/redyabigboss/Majelinux/releases)

---

## Contents

- [About](#about)
- [Screenshots](#screenshots)
- [Compatibility](#compatibility)
- [Required Steam launch option](#required-steam-launch-option)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [How it works](#how-it-works)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Contributing](#contributing)
- [License](#license)
- [Disclaimer](#disclaimer)

## About

Majelinux is a small, native Linux front-end for the Windows Majestic RP Launcher. It prepares the Grand Theft Auto V Proton prefix, installs the components the original Launcher needs, applies a narrow Wine compatibility patch to the selected Proton build, and starts the original `Majestic Launcher.exe` inside the GTA V compatibility environment.

The program is written in Rust and draws its GTK 3 interface through direct FFI calls. It has no third-party Rust dependencies and ships as a single ELF binary.

What it does:

- Detects Proton builds in Steam libraries, `compatibilitytools.d`, Flatpak Steam, Snap Steam, system folders, Heroic and Lutris, and accepts custom Proton folders.
- Installs the original Majestic Launcher, PowerShell, the `steam://` handler, an emoji font and a Russian keyboard-layout fix inside the GTA V prefix.
- Verifies those components on every **Play** and repairs prefix fonts, the emoji font, the `steam://` handler and the Russian layout fix when they are missing or outdated.
- Applies an in-place `ntdll.so` compatibility patch to the selected Proton build only when the expected code sequence is present. The original file is backed up first.
- Writes the Steam compatibility-tool mapping for app `271590`, adds `PROTON_ENABLE_WAYLAND=0` to the Steam launch options when it is missing, and starts Steam when needed.
- Launches the original Launcher through `protontricks-launch` with the correct Steam compatibility environment.
- Keeps the interface on the current page while Proton is being changed.
- Supports English and Russian, live installation logs, a debug window, and an update checker with SHA-256 verification.
- Can suspend the original Majestic Launcher after the game has been running for a while, reducing CPU and GPU load without terminating the Wine session.

The GTA V game files are not modified.

## Screenshots

<p align="center">
  <img src="docs/screenshots/general-1.0.0.png" alt="General page" width="420">
</p>

<p align="center">
  <img src="docs/screenshots/installation-1.0.0.png" alt="Installation page" width="420">
</p>

<p align="center">
  <img src="docs/screenshots/settings-1.0.0.png" alt="Settings page" width="420">
</p>

<p align="center">
  <img src="docs/screenshots/about-1.0.0-linux.png" alt="About page" width="420">
</p>

## Compatibility

> [!IMPORTANT]
> Only **Steam** Grand Theft Auto V **Legacy** with **Proton Experimental** is officially supported. Other configurations may work, but they have not been validated and are not covered by support.

| Component | Status | Notes |
| --- | :---: | --- |
| Grand Theft Auto V — Steam, Legacy edition | ✅ Supported | App ID `271590` |
| Grand Theft Auto V — Enhanced edition | ❌ Not supported | Different executable and compatibility requirements |
| Grand Theft Auto V — Rockstar Games Launcher | ❌ Not supported | The Launcher expects the Steam prefix layout |
| Grand Theft Auto V — Epic Games Store | ❌ Not supported | The Launcher expects the Steam prefix layout |
| Proton Experimental | ✅ Supported | The recommended and tested build |
| Other Proton versions (stable branches, GE-Proton, custom builds) | ⚠️ Needs testing | Detection works, stability is not guaranteed |
| Linux x86_64, X11 or Wayland session | ✅ Supported | The Windows Launcher runs through Proton |
| Windows, macOS | ❌ Not supported | Linux-only |

The Proton selector can list other builds because users may want to experiment. Listing a build is not a compatibility promise.

## Required Steam launch option

Set this launch option for Grand Theft Auto V in Steam:

```text
PROTON_ENABLE_WAYLAND=0 %command%
```

How to set it:

1. Open Steam.
2. Go to **Library**.
3. Right-click **Grand Theft Auto V** and choose **Properties**.
4. Open **General**.
5. Find **Launch Options**.
6. Paste `PROTON_ENABLE_WAYLAND=0 %command%` and close the window.

If other options are already present, keep them and put the variable before them:

```text
PROTON_ENABLE_WAYLAND=0 DXVK_HUD=1 %command%
```

Without `PROTON_ENABLE_WAYLAND=0`, the Wine/Proton Wayland driver can make the original Launcher unstable or prevent it from starting. Majelinux also adds this variable automatically to `localconfig.vdf` when it is missing, and exports it in the environment used by **Play**, but the Steam launch option above remains the recommended setup because Steam and other tools read it directly.

## Requirements

| Requirement | Details |
| --- | --- |
| OS | Linux x86_64 |
| Desktop | X11 or Wayland session with GTK 3 |
| Steam | Native, Flatpak or Snap installation |
| Game | Steam Grand Theft Auto V Legacy, installed and started at least once |
| Proton | Proton Experimental installed in Steam |
| Runtime | `protontricks`, GTK 3 |
| Build helper | `gcc` for the Russian layout shim |
| Downloads | `curl` or `wget` |
| Optional | `xdg-open` for opening the log folder |
| Build | Rust 1.85 or newer (edition 2024), Cargo |

The first **Play** or **Install** run checks for `protontricks` and `gcc`. If a package is missing, the interface shows the package-manager command for `pacman`, `apt`, `dnf`, `zypper` or `xbps-install`; installation continues automatically after the packages appear.

## Installation

### Prebuilt binary

Download the latest binary and its checksum:

```bash
curl -LO https://github.com/redyabigboss/Majelinux/releases/latest/download/Majelinux-linux-x86_64
curl -LO https://github.com/redyabigboss/Majelinux/releases/latest/download/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing
chmod +x Majelinux-linux-x86_64
./Majelinux-linux-x86_64
```

To keep the binary in `PATH`:

```bash
install -Dm755 Majelinux-linux-x86_64 "$HOME/.local/bin/Majelinux"
```

### From source

Install the build dependencies for your distribution. On Arch Linux:

```bash
sudo pacman -S --needed rust gtk3 protontricks gcc curl
```

On Debian or Ubuntu, install GTK 3 development files, `protontricks`, `gcc` and `curl`; use [rustup](https://rustup.rs/) if the distribution Rust is older than 1.85.

Build and install:

```bash
git clone https://github.com/redyabigboss/Majelinux.git
cd Majelinux
cargo build --release
./packaging/install.sh
```

`packaging/install.sh` installs the binary to `~/.local/bin/Majelinux`, the desktop entry to `~/.local/share/applications/Majelinux.desktop`, and the icons to the hicolor theme. To remove these files:

```bash
./packaging/uninstall.sh
```

The uninstall script does not delete user configuration, logs, Proton backups or the GTA V prefix.

### First run

1. Start Steam and make sure Grand Theft Auto V Legacy and Proton Experimental are installed.
2. Start Majelinux from the application menu or run `Majelinux`.
3. Open **Installation** and press **Install**, or press **Play** on the first page. **Play** starts the installation automatically when something is missing.
4. Select the Proton build in **Settings** if the default one is not the build you want.
5. When installation finishes, press **Play**.

Changing the Proton mapping requires Steam to be closed. Majelinux closes Steam, writes the mapping and starts Steam again.

## Usage

### Interface

| Page | Purpose |
| --- | --- |
| **General** | Starts the game and shows the current state |
| **Installation** | Runs the seven installation steps, shows package requirements and live logs |
| **Settings** | Interface language, Proton selection, custom Proton folders, Launcher arguments |
| **Additionally** | Debug mode with a live log window |
| **About** | Version, project link, license and update checker |

### Installation steps

| Step | What it does |
| --- | --- |
| Proton patch | Applies the `ntdll.so` compatibility fix to the selected Proton build |
| Proton for GTA V | Writes the compatibility-tool mapping for app `271590` into Steam `config.vdf` |
| PowerShell in prefix | Installs PowerShell into the GTA V prefix with `protontricks` |
| Majestic Launcher | Downloads and runs `MajesticLauncherSetup.exe` inside the prefix |
| steam:// handler | Creates `C:\majestic\steam-run.bat` and registers the `steam://` URL handler |
| Emoji font | Installs a renamed Twemoji font as `seguiemj.ttf` (optional) |
| Russian layout fix | Builds `nolcall.so`, which removes `LC_ALL=C` from the Launcher environment. The shim is verified and rebuilt automatically on every **Play**. |

### Launcher arguments

The **Arguments** field is passed to `Majestic Launcher.exe`. The default is:

```text
-disable-gpu
```

The reset button restores the default. Additional arguments for `protontricks-launch` can be set with `protontricks_args` in the configuration file.

### Launcher cleanup

After GTA V has been running for the configured delay, Majelinux can reduce the resources used by the original Majestic Launcher. The default is `suspend` after 60 seconds.

| Mode | Behaviour |
| --- | --- |
| `suspend` | Sends `SIGSTOP` to all Majestic Launcher processes, hides their windows, and resumes them if the game returns. After the game exits, the Launcher is terminated with `SIGTERM`, then `SIGKILL` after two seconds. This is the default and the safest mode. |
| `renderers` | Repeatedly terminates Majestic Launcher CEF renderer processes while the game runs. |
| `all` | Terminates all Majestic Launcher processes after the delay. This can end the Wine session and disconnect the game. A guard file disables this mode after a detected failure. |
| `off` | No cleanup. |

The settings are stored in `~/.config/Majelinux/config.ini`:

```ini
[General]
extra_args=-disable-gpu
proton=
language=en
debug=false
launcher_trim=suspend
launcher_trim_delay=60
protontricks_args=
```

`proton` is empty for the automatically selected build, or `path:/absolute/path` for a custom build. `custom_proton` lines add custom Proton folders.

### Command line

```text
Majelinux --version
Majelinux --trim-launcher <off|renderers|all|suspend> <delay-seconds>
Majelinux --wait-pid <pid>
```

`--trim-launcher` is used internally by the Launcher cleanup process. `--wait-pid` is used by the self-updater to wait for the old process to exit before starting the new binary.

### Environment

| Variable | Effect |
| --- | --- |
| `MAJELINUX_NO_SELF_UPDATE` | Disables the built-in updater when set to a non-empty value other than `0` |
| `STEAM_EXTRA_COMPAT_TOOLS_PATHS` | Adds directories to Proton discovery |
| `XDG_CONFIG_HOME` | Changes the configuration directory |
| `XDG_STATE_HOME` | Changes the state and log directory |
| `XDG_CACHE_HOME` | Changes the download cache directory |

### Files and directories

| Path | Contents |
| --- | --- |
| `~/.config/Majelinux/config.ini` | User settings |
| `~/.local/state/Majelinux/` | State, lock file, update staging, Proton backups |
| `~/.local/state/Majelinux/logs/` | Installation, launch, debug and trim logs |
| `~/.local/state/Majelinux/proton-backup/` | Backups of patched `ntdll.so` files |
| `~/.cache/Majelinux/` | Downloaded installer and emoji font |
| `steamapps/compatdata/271590/pfx` | GTA V Proton prefix |
| `steamapps/common/Grand Theft Auto V` | GTA V game directory |

`XDG_CONFIG_HOME`, `XDG_STATE_HOME` and `XDG_CACHE_HOME` replace the corresponding `~/.config`, `~/.local/state` and `~/.cache` prefixes.

## How it works

### Launch flow

1. Load settings and migrate the old state directory when needed.
2. Check that the original Launcher exists in the GTA V prefix.
3. Check for `protontricks` and `gcc`, and wait for the user to install missing packages.
4. Ensure Steam is running.
5. Prepare the GTA V prefix for the selected Proton build when its `config_info` does not match.
6. Add `PROTON_ENABLE_WAYLAND=0` to the Steam launch options for app `271590` when missing.
7. Apply the Proton `ntdll.so` patch when the exact compatible sequence is present.
8. Run a pending Majestic Launcher update if one is waiting in the prefix.
9. Create the `S:` drive link to the Steam library.
10. Start the Launcher with `protontricks-launch --appid 271590 <launcher> <arguments>`, using the GTA V compatibility data path, Steam client path and app IDs.
11. Start the Launcher cleanup watcher after the game process appears.
12. In debug mode, watch new Wine processes in the log, tail the Launcher output, and keep the interface responsive.

The original Launcher is not replaced. Majelinux starts it inside the same Proton prefix that Steam uses for GTA V, so the game, the Launcher and the Majestic RP client share one Wine environment.

### Project structure

```text
Majelinux/
├── Cargo.toml                  Rust package and release profile
├── Cargo.lock                  Locked dependency graph (no third-party crates)
├── LICENSE                     MIT license
├── README.md                   English documentation
├── README.ru.md                Russian documentation
├── assets/
│   ├── icon.png                Application icon
│   ├── icon.svg                Scalable application icon
│   └── fonts/
│       ├── GoogleSans.ttf      Bundled interface font
│       └── OFL.md              Font license
├── packaging/
│   ├── install.sh              User-level installation
│   ├── uninstall.sh            User-level removal
│   ├── release.sh              Reproducible release archive and checksums
│   └── Majelinux.desktop       Desktop entry
└── src/
    ├── main.rs                 Entry point and command-line dispatch
    ├── ffi.rs                  GTK 3, GLib, GObject, Cairo and libc bindings
    ├── i18n.rs                 English and Russian strings
    ├── ui/
    │   ├── mod.rs              Window, pages, state, callbacks, update UI
    │   ├── widgets.rs          Widget helpers and symbolic icons
    │   └── css.rs              GTK CSS theme
    └── core/
        ├── diag.rs             Wine process diagnostics
        ├── font.rs             TrueType name-table rewriting
        ├── install.rs          Prefix installation steps
        ├── launch.rs           Launch orchestration
        ├── launchopts.rs       Steam launch-option writer
        ├── log.rs              Buffered logging and log tailing
        ├── net.rs              Download helpers
        ├── paths.rs            XDG and Steam paths
        ├── process.rs          Process, signal and /proc helpers
        ├── proton.rs           Proton discovery and ntdll patching
        ├── settings.rs         INI settings
        ├── sha256.rs           SHA-256 implementation
        ├── steam.rs            Steam library discovery
        ├── trim.rs             Launcher cleanup watcher
        ├── update.rs           Self-update pipeline
        ├── util.rs             Shell splitting and small helpers
        └── vdf.rs              Valve Data Format parser and writer
```

### Proton patch

The patch targets a single instruction sequence in `ntdll.so`. It restores the Windows `RCX` register when a syscall returns, which the original Launcher expects from Wine. Majelinux:

- reads the selected Proton build;
- counts the exact sequence;
- applies the patch only when it occurs exactly once;
- writes the result atomically;
- verifies the patched file;
- stores the original `ntdll.so` under the state directory.

Builds where Wine already restores `RCX` are used without changes. Builds without the expected sequence are also used as-is. A read-only Proton directory is never modified. The game files are not touched.

### Self-update

On startup, Majelinux asks the GitHub Releases API for the latest release of `redyabigboss/Majelinux`. When a newer version exists, the updater:

1. downloads `SHA256SUMS` and `Majelinux-linux-x86_64`;
2. verifies the SHA-256 checksum;
3. checks that the file is an ELF binary and that it runs with `--version`;
4. copies it next to the current executable, keeps the previous binary in the state directory, and atomically replaces the executable;
5. starts the new binary with `--wait-pid <old-pid>` and exits.

Package-managed installations under `/usr`, `/nix/store` or `/app` refuse self-update and must be updated by the package manager.

### Logs

Every launch creates a timestamped log in `~/.local/state/Majelinux/logs/`. The Installation and Debug pages show the live log. Old logs are cleaned up on startup. The Launcher cleanup writes its decisions to `trim.log`.

## Troubleshooting

| Problem | Solution |
| --- | --- |
| `No graphical session found` | Start Majelinux inside a desktop session with a valid `DISPLAY` or `WAYLAND_DISPLAY`. |
| `Majelinux is already running` | Close the other instance. The lock is released automatically when the process exits. |
| `GTA V not found` | Install the Steam Legacy edition and start it once from Steam. |
| `Prefix 271590 not found` | Start GTA V once from Steam so the Proton prefix is created. |
| `Launcher not found in the prefix` | Run **Installation** again and complete the **Majestic Launcher** step. |
| `Steam did not close` | Close Steam manually and press **Play** again. The compatibility mapping is written only while Steam is stopped. |
| `Pattern found N times ... nothing was changed` | The selected Proton build is not compatible with the patch. Use Proton Experimental. |
| `The release has no checksum for this build` | The release is incomplete or the network returned an HTML page. Retry later. |
| `The downloaded file does not match its checksum` | Delete `~/.local/state/Majelinux/update/` and try again. |
| `Majelinux is installed by a package manager` | Update the package with your package manager instead of the built-in updater. |
| Launcher or game crashes on start | Set `PROTON_ENABLE_WAYLAND=0 %command%`, select Proton Experimental, and inspect the latest log. |
| No game window after **Play** | Check the launch log, make sure the original Launcher is installed, and verify that the `steam://` handler step is complete. |
| Emoji are missing in the Launcher | The emoji step is optional; rerun it from **Installation**. |
| Launcher stays on screen during the game | Check `~/.local/state/Majelinux/logs/trim.log`; the default delay is 60 seconds and the mode is `suspend`. |
| Update check fails on startup | Automatic checks fail silently; open **About** and run a manual check to see the error. |

For a detailed log, enable **Debug mode** on the **Additionally** page. The debug window keeps the full output visible and stops the prefix when you close it.

## FAQ

**Does Majelinux modify GTA V?**
No. It works with the Proton prefix, the selected Proton build, Steam configuration and the original Majestic Launcher. Game files are not modified.

**Does it work with GTA V Enhanced?**
No. Only the Legacy edition is supported.

**Does it work with the Rockstar Games Launcher or Epic Games Store version?**
No. The Launcher expects the Steam prefix and Steam app ID `271590`.

**Does it download GTA V?**
No. GTA V must be installed and owned on Steam.

**Can I use GE-Proton or another Proton build?**
The selector can detect and try other builds, but only Proton Experimental is officially supported. Treat other builds as experimental.

**Why does changing Proton close Steam?**
Steam keeps `config.vdf` open and may overwrite changes. Majelinux closes Steam, writes the compatibility mapping, verifies it, and starts Steam again.

**Why is the original Launcher suspended instead of closed?**
Closing the Launcher can tear down the Wine session and disconnect the game. Suspension stops CPU and GPU work while keeping the session alive. After the game exits, the Launcher is terminated and the resources are released.

**Is there a CLI-only mode?**
No. The program requires a graphical session. The command-line flags are limited to version output and internal helper modes.

**How do I uninstall?**
Run `./packaging/uninstall.sh`, then remove `~/.config/Majelinux`, `~/.local/state/Majelinux` and `~/.cache/Majelinux` if you also want to delete settings, logs and cached downloads.

## Contributing

Issues and pull requests are welcome. Before submitting a change:

```bash
cargo fmt --check
cargo test --release
cargo build --release
```

Keep the project free of third-party Rust crates, keep the GTK 3 interface working on both X11 and Wayland, and do not add code that modifies GTA V game files. Describe the tested Proton build and distribution in the pull request.

Maintained by [@redyabigboss](https://github.com/redyabigboss).

## License

[MIT](LICENSE) © 2026 Qustsu

The bundled Google Sans font is distributed under the SIL Open Font License; see [`assets/fonts/OFL.md`](assets/fonts/OFL.md). The emoji font downloaded at runtime is based on Twemoji (CC-BY 4.0) and Mozilla `twemoji-colr` (Apache License 2.0).

## Disclaimer

Majelinux is an unofficial community project. It is not affiliated with Rockstar Games, Take-Two Interactive, Valve Corporation, Majestic RP or the Majestic Launcher developers. Grand Theft Auto V, Rockstar Games, Take-Two, Steam, Proton and Majestic RP are trademarks of their respective owners. A legally purchased copy of Grand Theft Auto V is required.

Use the software at your own risk. The authors are not responsible for bans, data loss, account restrictions or damage caused by third-party software or server rules.
