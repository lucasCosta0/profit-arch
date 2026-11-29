
# Profit for Arch Linux

Unofficial Arch Linux packaging for **Nelogica Profit**, the Brazilian trading and market analysis platform.

This project repackages the official Nelogica RPM for use on Arch Linux, providing a native Linux installation without requiring Wine or a Windows virtual machine.

> **Disclaimer:** This is an unofficial community packaging project. It is not affiliated with, endorsed by, or supported by Nelogica. Profit and its trademarks belong to their respective owners.

## Features

- Installs the official Nelogica Profit application from its RPM distribution.
- Integrates with Arch Linux package management through `makepkg`.
- Provides a Wayland-aware launcher.
- Supports native Wayland through Electron/Chromium Ozone.
- Supports XWayland as a fallback.
- Allows manual selection of the rendering backend.
- Optional diagnostic logging.
- Preserves the vendor application rather than modifying its core binaries.

## Compatibility

| Component | Status |
|---|---|
| Arch Linux | Tested |
| x86_64 | Supported |
| COSMIC Desktop | Tested |
| Wayland | Tested |
| XWayland | Tested |
| AMD graphics / Mesa | Tested |
| Genial login | Tested |

**Test environment:** Arch Linux, COSMIC Desktop, Wayland, AMD GPU and Mesa.

Other desktop environments and GPU configurations may work but have not necessarily been tested.

## Requirements

Install the required build tools:

```bash
sudo pacman -S --needed base-devel libarchive
```

The package declares its runtime dependencies in the `PKGBUILD`.

For AMD graphics, the following Mesa components are recommended:

```bash
sudo pacman -S --needed \
  mesa \
  vulkan-radeon \
  libva-mesa-driver \
  xorg-xwayland
```

`xorg-xwayland` is needed only if you want XWayland support.

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/lucasCosta0/profit-arch.git
cd profit-arch
```

Replace `YOUR_USERNAME` with the GitHub account hosting this repository.

### 2. Obtain the official Profit RPM

Download the official Profit RPM from Nelogica or your authorized broker distribution channel.

Place the downloaded file in the project directory and rename it:

```text
profit.rpm
```

The directory should look like this:

```text
profit-arch/
├── PKGBUILD
├── profit-launcher
├── README.md
└── profit.rpm
```

The RPM is not distributed with this repository. Users must obtain it through an authorized source.

### 3. Verify the RPM checksum

The current package definition uses this SHA-256 checksum:

```text
46709ebc8190b52d60a78942f1d12f561263d0ec4f0f88e3437c185954fbe295
```

Verify the downloaded file:

```bash
sha256sum profit.rpm
```

The checksum must match the value in `PKGBUILD`. If Nelogica releases a new RPM, update the package version and checksum accordingly.

### 4. Build and install

```bash
makepkg -si
```

This extracts the RPM payload, installs the launcher and creates a native Arch package.

To rebuild from a clean working directory:

```bash
makepkg -Csi
```

## Wayland and XWayland

The package includes a Wayland-aware launcher.

By default, it detects the current graphical session:

- Wayland session: uses native Wayland.
- X11 session: uses XWayland.
- Explicit override: controlled through `PROFIT_OZONE_PLATFORM`.

### Native Wayland

```bash
profit
```

Or explicitly:

```bash
PROFIT_OZONE_PLATFORM=wayland profit
```

### XWayland

```bash
PROFIT_OZONE_PLATFORM=x11 profit
```

### Automatic Chromium backend selection

```bash
PROFIT_OZONE_PLATFORM=auto profit
```

This leaves platform selection to Chromium.

### Diagnostic logging

To enable Electron/Chromium diagnostic logging:

```bash
PROFIT_LOG=1 profit
```

## Launcher

The launcher is intentionally kept separate from the vendor executable.

```bash
#!/usr/bin/env bash
set -euo pipefail

app=/usr/lib/profit/Profit

if [[ ! -x "$app" ]]; then
  printf 'Profit: executable not found: %s\n' "$app" >&2
  exit 127
fi

platform="${PROFIT_OZONE_PLATFORM:-}"

if [[ -z "$platform" ]]; then
  if [[ -n "${WAYLAND_DISPLAY:-}" ]]; then
    platform=wayland
  else
    platform=x11
  fi
fi

case "$platform" in
  wayland|x11|auto) ;;
  *)
    printf 'Invalid PROFIT_OZONE_PLATFORM=%q (use wayland, x11 or auto)\n' "$platform" >&2
    exit 2
    ;;
esac

args=()

if [[ "$platform" != auto ]]; then
  args+=("--ozone-platform=$platform")
fi

if [[ "${PROFIT_LOG:-0}" == 1 ]]; then
  args+=(--enable-logging=stderr)
fi

exec "$app" "${args[@]}" "$@"
```

## Troubleshooting

### Application does not start

Run:

```bash
PROFIT_LOG=1 profit
```

Check that the application executable exists:

```bash
ls -l /usr/lib/profit/Profit
```

### Graphics problems under Wayland

Try XWayland:

```bash
PROFIT_OZONE_PLATFORM=x11 profit
```

### Telemetry logging DNS warning

Some application versions may emit an error involving the `usagelogs.nelogica.com.br` telemetry endpoint.

A malformed hostname may appear in the application's log output even when the system DNS and TLS connectivity work.

This warning does not necessarily indicate a failure of the trading connection.

### Missing dependencies

Check package dependencies:

```bash
pacman -T \
  alsa-lib at-spi2-core atk cairo cups dbus expat \
  gcc-libs glib2 gtk3 libdrm libnotify libx11 libxcb \
  libxcomposite libxdamage libxext libxfixes libxkbcommon \
  libxrandr libxtst mesa nspr nss pango systemd-libs xdg-utils
```

Install any missing dependencies using `pacman`.

## Uninstallation

Remove the package:

```bash
sudo pacman -R profit-bin
```

To remove the package and dependencies that are no longer required by other packages:

```bash
sudo pacman -Rns profit-bin
```

## Limitations and testing

Successful application launch, Genial login, graphics rendering and native Wayland operation have been verified in the reference environment.

These tests do not establish that every trading feature works correctly.

In particular, validate the following before using the application for live trading:

- Real-time B3 market data.
- Full-depth order book updates.
- Time and sales.
- Order submission and cancellation.
- Stop and bracket orders.
- Chart indicators and drawing tools.
- Long-running stability during a complete trading session.

Do not assume that all Windows-version features are available or behave identically under Linux.

## Security and distribution

This repository contains packaging scripts and a launcher, not the proprietary Profit application itself.

- Obtain the RPM from Nelogica or an authorized broker.
- Do not redistribute proprietary application binaries without permission.
- Inspect the `PKGBUILD` before building.
- Verify the RPM checksum.
- Never submit real orders solely to test installation or compatibility.

## Contributing

Bug reports, compatibility reports, packaging improvements and documentation contributions are welcome.

When reporting an issue, include:

- Arch Linux version and kernel.
- Desktop environment.
- Wayland or XWayland.
- GPU model and Mesa version.
- Profit package version.
- Relevant diagnostic logs.

Please do not include account credentials, personal information or sensitive trading data.

## License

The packaging scripts and documentation may be distributed under the MIT License.

The Nelogica Profit application, its assets and trademarks remain the property of their respective owners and are subject to their own licenses and terms.

---

**Unofficial project maintained by the Arch Linux community.**
