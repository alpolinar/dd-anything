# Changelog

All notable changes to **dd-anything** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.4] - 2026-12-30

### Fixed

- **Finder & Desktop Backdrop Filtering**: Prevented Finder's desktop backdrop and other immovable non-window elements from being mistaken for real app windows, fixing failed Finder window reopening, shadowed Finder windows, and incorrect active-display detection while preserving standard, fixed-size, minimized, and fullscreen windows.
- **Keychain License Preservation**: Protected saved license data from being overwritten by a fallback trial record when macOS Keychain temporarily fails to read it, added Keychain accessibility checks before activating or deactivating a device, and re-verified stored license state before saving updates.

## [1.0.3] - 2026-12-30

### Added

- **Unexpected Desktop-Switch Notice**: Added a persistent, non-activating on-screen notice (with **Got it** and **Don't remind this session** actions) when summoning an app or scratchpad window unexpectedly causes macOS to switch Desktops, guiding you to assign the app to **All Desktops** from its Dock menu.

### Fixed

- **Multi-Space Setup Guidance**: Clarified across Settings, Onboarding, and the README that macOS keeps single-Space minimized windows tied to their original Desktop, so **Dock → Options → Assign To → All Desktops** applies to both **Hide App** and **Minimize Window** modes.

## [1.0.2] - 2026-12-27

### Fixed

- **Settings & Utility Windows on Active Space**: Settings, Onboarding, and Trial Ended windows now open and migrate reliably onto the active macOS Desktop Space and invocation display—preserving same-display position and centering when invoked on another display—without switching Spaces or interfering with global visor hotkeys.
- **Focus Restoration Accuracy**: Fixed stale focus restoration after Dock, Spotlight, Exposé, and missed-activation interactions so dismissing a visor no longer jumps focus back to an unrelated window.

## [1.0.1] - 2026-12-22

### Fixed

- Fixed multi-monitor **left** and **right** screen-edge visor summons getting stuck as a narrow sliver and timing out for terminals (such as kitty) and other narrow-capable apps when unrolling along a shared monitor seam.
- Added character-cell rounding headroom to collapsed size-unroll animation bounds and prevented apps with larger minimum window sizes from bleeding across adjacent monitor edges during right- and bottom-edge transitions.

## [1.0.0] - 2026-12-22

Initial public release of **dd-anything** for macOS 14+ (Universal Binary for Apple Silicon & Intel).

### Added

- **Drop-Down Apps**: Summon and hide any macOS application as a drop-down window via global shortcuts or optional modifier double-taps (`⌥`, `⌃`, `⌘`, `⇧`), with auto-launch support, 1-click starter app presets during onboarding (`⌃⌥1`–`⌃⌥0`, up to 10 shortcut-bound apps plus unlimited menu-bar launching), and `Hide App` or `Minimize Window` dismiss modes.
- **Temporary Scratchpad**: Grab any active window (`⌃⌥G`), toggle it (`⌃⌥Space`), or pin/unpin it (`⌃⌥P`) with **Smart Hide**, **Tuck Off-Screen**, and **Minimize to Dock** modes, plus automatic window position and size restoration on release or app quit.
- **Flexible Placement & Multi-Monitor Support**: Snap windows to `top`, `bottom`, `left`, `right`, or `center` with customizable width, height, and margins on either the active-window screen or the mouse-cursor screen, with manual resize memory, drag-away detach, and smooth display/wake adaptation.
- **Native macOS Integration**: Built with 100% public macOS APIs (non-SIP) with support for macOS Spaces, Mission Control and App Exposé, Fullscreen Space feedback, Stage Manager, macOS built-in Window Tiling, notch displays, interactive shortcut recording (including CJK IME layout fallback), and Launch at Login.
- **Privacy-First Permissions & Diagnostics**: Standard global shortcuts require no Input Monitoring permission (requested only if you enable a double-tap shortcut), Screen Recording is never requested, and **Export Diagnostics…** creates a reviewable plain-text report with zero window titles, keystrokes, or user paths alongside direct support routing at `https://dd-anything.app/support`.
- **Optional AeroSpace Integration**: Completely dormant on standard macOS; opt-in **AeroSpace** coexistence (auto-floating grabbed windows, active-workspace summoning, and copyable `aerospace.toml` rules) under a progressively disclosed **Advanced** Settings tab.
- **14-Day Free Trial, One-Time Licensing & Auto-Updates**: Full-featured 14-day free trial with Polar.sh one-time license activation and Customer Portal device management, a signed and notarized drag-to-Applications DMG installer, and Sparkle 2 automatic updates (Stable & Beta channels).

[1.0.4]: https://github.com/alpolinar/dd-anything/releases/tag/v1.0.4
[1.0.3]: https://github.com/alpolinar/dd-anything/releases/tag/v1.0.3
[1.0.2]: https://github.com/alpolinar/dd-anything/releases/tag/v1.0.2
[1.0.1]: https://github.com/alpolinar/dd-anything/releases/tag/v1.0.1
[1.0.0]: https://github.com/alpolinar/dd-anything/releases/tag/v1.0.0
