# dd-anything

**dd-anything** ("Drop-Down Anything") is a native macOS menu-bar utility built for **standard macOS** that turns any application or window into an instant drop-down visor via global keyboard shortcuts. It also includes opt-in integration for tiling window managers such as **AeroSpace**. Built 100% on standard macOS APIs—no disabling System Integrity Protection (SIP) required.

> This repository hosts public releases, release notes, user documentation, and the issue tracker for **dd-anything**.

## Download & Install

- **Latest Release (v1.0.1):** [Download DDAnything-latest.dmg](https://downloads.dd-anything.app/DDAnything-latest.dmg) or versioned [DDAnything-1.0.1.dmg](https://downloads.dd-anything.app/DDAnything-1.0.1.dmg) (signed & notarized Universal Binary for Apple Silicon and Intel, macOS 14.0+, styled drag-to-Applications DMG)
- **Trial & Licensing:** Full-featured **14-day free trial** (no account or credit card required), followed by a **one-time license** covering up to **3 Macs**, managed under **Settings → License** (with Polar Customer Portal device management and offline grace).
- **Automatic Updates:** Powered by Sparkle 2 under **Settings → General → Software Updates** (supporting Stable and Beta channels).
- **Release History:** See [CHANGELOG.md](CHANGELOG.md) and [GitHub Releases](https://github.com/alpolinar/dd-anything/releases).

## Features

- **Drop-Down Apps**: Assign global shortcuts (or optional modifier double-taps: `⌥`, `⌃`, `⌘`, `⇧`) to summon and hide any macOS application as a drop-down window, auto-launching closed apps when needed.
- **Temporary Scratchpad**: Temporarily grab any active window (`⌃⌥G`), show/hide it (`⌃⌥Space`), or pin/unpin it (`⌃⌥P`). Supports **Smart Hide**, **Tuck Off-Screen**, and **Minimize to Dock** modes without hiding other windows of the same app, and restores the window's original position and size on release or app quit.
- **Flexible Placement & Multi-Monitor Support**: Snap windows to the `top`, `bottom`, `left`, `right`, or `center` of a screen with adjustable width, height, and margins. Target either the screen with the active window (default) or the screen under the mouse pointer.
- **Smart Window Behavior**: Remembers manual resizes, keeps a window open if you drag it away, hides windows cleanly when toggled, and adapts smoothly across display changes and sleep/wake.
- **Privacy-First & Zero Extra Prompts**: Standard global shortcuts require no Input Monitoring permission. Double-tap modifier shortcuts activate Input Monitoring only if you choose to enable one. Raw keystrokes, mouse clicks, and arbitrary window titles are never logged or inspected, and Screen Recording permission is never requested.
- **Optional Window Manager Integration**: Completely off by default on standard macOS. Optional **AeroSpace** integration (auto-floating, active-workspace summoning, and copyable `aerospace.toml` rules) for tiling window manager setups.

## Requirements

- **macOS 14.0 (Sonoma)** or later (Apple Silicon and Intel)
- **Accessibility** permission (guided by the in-app setup assistant)
- **Input Monitoring** permission *(optional — only requested if you enable a double-tap modifier shortcut)*
- Standard macOS security intact (uses only public macOS APIs)

## Default Shortcuts

Scratchpad shortcuts work out of the box, and during first-run setup you can add everyday installed apps with one click (automatically assigned `⌃⌥1` through `⌃⌥0`, up to 10 shortcut-bound apps; additional apps can still be opened from the menu bar):

| Shortcut | Action |
| :--- | :--- |
| `⌃⌥G` | Grab current window into **Scratchpad** |
| `⌃⌥Space` | Show / hide **Scratchpad** window |
| `⌃⌥P` | Pin / unpin active drop-down window |
| `⌃⌥1` – `⌃⌥0` | Toggle starter apps added during Quick Setup (customizable) |

Click the **dd-anything** menu-bar icon and open **Settings** (`General`, `Apps`, `Scratchpad`, `License`, plus `Advanced` when revealed) to add apps, record custom shortcuts, tune screen placement, or adjust hide behavior.

## Permissions & Privacy

- **Accessibility** *(required)*: macOS requires this permission so `dd-anything` can slide, resize, hide/minimize, and track your chosen windows—it never reads your screen or typing.
- **Input Monitoring** *(optional)*: Only needed if you configure a double-tap modifier shortcut (`⌥⌥`, `⌃⌃`, `⌘⌘`, `⇧⇧`). When enabled, `dd-anything` watches only modifier tap timing and whether another key was pressed—never raw keycodes, typed text, or clicks.
- **Screen Recording**: Never requested or used.
- **Privacy-Safe Diagnostics**: Under **Settings → General → Diagnostics** (or the `?` menu in the menu-bar popover), **Export Diagnostics…** saves a plain-text `.txt` report of recent `dd-anything` logs, app/macOS versions, display bounds, and sanitized settings—never window titles, keystrokes, shortcuts, license keys, or user file paths—so you can review it before sharing. License keys are also never logged or stored unmasked. You can also reach **Contact Support…** (`https://dd-anything.app/support`) directly alongside **Export Diagnostics…**.

## Documentation & Support

- [Website](https://dd-anything.app)
- [Support Portal](https://dd-anything.app/support)
- [Troubleshooting Guide](docs/troubleshooting.md) — Permissions, Spaces & Fullscreen behavior, Stage Manager, AeroSpace setup, licensing, updates, and exporting diagnostics
- [Report a Bug](https://github.com/alpolinar/dd-anything/issues/new?template=bug_report.yml)
- [Request a Feature](https://github.com/alpolinar/dd-anything/issues/new?template=feature_request.yml)
- [Changelog](CHANGELOG.md)
- [Security Policy](SECURITY.md)
- [License](LICENSE)
