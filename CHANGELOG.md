# Changelog

All notable changes to **dd-anything** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- **CDN Downloads & Automatic Updates (`https://downloads.dd-anything.app`)**: Powered direct release downloads (`DDAnything-latest.dmg`, `DDAnything-beta-latest.dmg`, and versioned archives) via Cloudflare R2 alongside Sparkle 2 automatic in-app updates supporting Stable and Beta channels.
- **Styled Drag-to-Applications DMG Installer**: Added a styled Retina DMG installer with a custom volume icon and drag-to-`/Applications` layout.
- **Sparkle 2 Auto-Updates (`Settings → General → Software Updates`)**: Integrated manual update checks, automatic check/download preferences, and Stable/Beta channel selection.

## [0.1.0] - 2026-12-13

### Added

- **Native macOS 14+ Menu-Bar App**: Built with 100% public macOS APIs without disabling System Integrity Protection (SIP).
- **Per-App Visors**: Summon and hide any configured macOS application as a drop-down visor (`Hide App` or `Minimize Window` dismiss strategies, optional auto-launch, and quick-setup starter presets).
- **Ad-Hoc Scratchpad**: Grab any frontmost window (`⌃⌥G`), toggle it (`⌃⌥Space`), and pin/unpin it (`⌃⌥P`) with smart hide, tuck off-screen, and minimize modes plus automatic frame restoration on release or graceful app quit.
- **Flexible Placement & Multi-Monitor Targeting**: Anchor visors to `top`, `bottom`, `left`, `right`, or `center` with customizable width/height ratios and margins; target either the active-window screen or the mouse-cursor screen.
- **Smart Window Lifecycle & Ergonomics**: Smooth cross-monitor snapping, live manual resize memory, post-resize re-centering, drag-away detach, toggle hiding for externally activated visors, and debounced display/wake settling.
- **Global Shortcuts & Interactive Recorder**: Standard global shortcut chords with zero Input Monitoring prompts, optional lazy modifier double-tap triggers (`⌥`, `⌃`, `⌘`, `⇧`), interactive shortcut capture with conflict detection, and CJK IME ASCII layout fallback.
- **Native UI & Guided Onboarding**: Menu-bar popover with status feedback and app icons, multi-tab Settings window (`General`, `Apps`, `Scratchpad`, and optional `Advanced` / `Window Managers`), Launch at Login support, and guided Accessibility setup.
- **Native macOS Spaces, Mission Control & Fullscreen Spaces**: Active-Space visibility tracking, sticky `Assign To → All Desktops` Space-switch preservation, contextual `Dismiss Mode` multi-Space guidance, Mission Control / App Exposé auto-hide, and smooth handling for native green-button Fullscreen Spaces with brief on-screen feedback.
- **Stage Manager, Built-In Window Tiling & Notch Display Support**: Accurate active-stage tracking under Stage Manager, built-in macOS Window Tiling detach detection without overwriting saved resize ratios, and notch-safe screen clamping on built-in displays.
- **Opt-In AeroSpace Coexistence**: Dormant on standard macOS setups; supports auto-floating grabbed scratchpad windows, summoning visors to the active workspace, and copying recommended `aerospace.toml` rules.
- **Portable Configuration**: Atomic `config.json` persistence with `$XDG_CONFIG_HOME`, `~/.config/dd-anything`, and `~/Library/Application Support/dd-anything` lookup precedence plus automatic corrupt-file backup recovery.

### Fixed

- **Dock Minimize Window Sizing**: Prevented `Minimize Window` and scratchpad minimize dismissal from collapsing windows to a tiny sliver in the Dock, and improved multi-Space restore settling.
- **Multi-Desktop Sticky Visor Focus-Loss**: Prevented sticky (`Assign To → All Desktops`) visors from falsely auto-hiding when switching Spaces.

[0.1.0]: https://github.com/alpolinar/dd-anything/releases/tag/v0.1.0
