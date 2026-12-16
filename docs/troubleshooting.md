# Troubleshooting Guide

Answers and quick fixes for common **dd-anything** setup and macOS behavior questions.

## Accessibility Permission

**dd-anything** requires macOS Accessibility permission to move, resize, hide, and track drop-down windows. It never reads screen pixels or typed text.

- **Granting permission:** Open **System Settings → Privacy & Security → Accessibility** and enable **dd-anything**.
- **Shortcuts stop moving windows after an app update:** macOS occasionally caches an older app signature for Accessibility. Open **System Settings → Privacy & Security → Accessibility**, toggle **dd-anything** off and back on (or remove and re-add `DDAnything.app` with `-` / `+`), then relaunch **dd-anything**.

## Double-Tap Shortcuts & Input Monitoring

- Standard global shortcut chords (such as `⌃⌥Space`) use standard macOS hotkey APIs and **do not** require Input Monitoring permission.
- **Input Monitoring** is only needed if you explicitly configure a **double-tap modifier** trigger (`⌥⌥`, `⌃⌃`, `⌘⌘`, or `⇧⇧`).
- If a double-tap trigger stops responding, check **System Settings → Privacy & Security → Input Monitoring** and ensure **dd-anything** is enabled.

## macOS Spaces & Native Fullscreen Spaces

- **Making a drop-down app follow you across Desktops (Spaces):**
  - By default, `Hide App` hides an application cleanly with no Dock thumbnails.
  - To follow you across Desktops without switching Spaces, right-click the app's Dock icon and choose **Options → Assign To → All Desktops**, or set its **Dismiss Mode** to **Minimize Window** in **Settings → Apps**.
- **Summoning from a green-button Fullscreen Space:**
  - Standard macOS APIs do not allow third-party apps to overlay windows on top of a native Fullscreen Space.
  - When you press a visor shortcut from a Fullscreen Space, **dd-anything** relies on macOS to switch to a Desktop Space and snap the window there. Ensure **System Settings → Desktop & Dock → When switching to an application, switch to a Space with open windows** is enabled.

## Stage Manager & Built-In Window Tiling

- **Stage Manager:** **dd-anything** filters Stage Manager's off-stage thumbnail strips so re-summoning an off-stage visor brings it straight back into the active stage.
- **macOS Window Tiling:** Tiling a drop-down window using macOS's built-in tiling controls detaches it naturally without overwriting your saved drop-down resize dimensions.

## AeroSpace Integration

- Tiling window manager integration is **off by default** on standard macOS setups.
- To configure **AeroSpace**, open **Settings → General → Advanced → Show Advanced / Window Managers** (this tab also appears automatically when AeroSpace is detected).
- From the **Window Managers** tab, you can enable auto-floating for grabbed scratchpad windows, summon visors to your active workspace, and copy the recommended `aerospace.toml` rules.

## Exporting Diagnostics for Bug Reports

If you run into unexpected window placement, Space-switching, or shortcut behavior:

1. Open **Settings → General → Diagnostics** (or click the `?` menu in the menu-bar popover) and choose **Export Diagnostics…**.
2. Save the generated `dd-anything-diagnostics-*.txt` file.
3. **Review the file before sharing it publicly:**
   - The export **never** includes window titles, keystrokes, shortcuts, keycodes, license keys, or your macOS username/home paths.
   - It **does** include configured app bundle identifiers (e.g., `com.apple.Notes`), display geometry, sanitized settings, and recent `dd-anything` log lines—so inspect it first if you configure internal/work apps before attaching it to a public GitHub issue.
