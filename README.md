# Zoolander Unified Scrolling

A unified single-file Zoolander window manager configuration built around the **scrolling layout**.

## Layout

- Every workspace uses the scrolling layout — a horizontal ribbon of columns that scrolls continuously
- 10 workspaces split across 2 monitors: **DP-1** (1–5), **DP-3** (6–10)
- Each monitor has its own independent ribbon; columns never cross between monitors or outside their assigned workspace range
- Columns can be shifted within a ribbon, moved to adjacent workspaces on the same monitor, or pushed to another monitor entirely
- Column width presets cycle through 25%, 50%, 75%, 100%

## Navigation

- `Super+1–5` jump to DP-1 workspaces 1–5; `Super+6–9` and `Super+0` jump to DP-3 workspaces 6–10
- `Super+Ctrl+1–5` move the focused column to a DP-1 workspace; `Super+Ctrl+6–9` / `Super+Ctrl+0` to DP-3
- `Super+Ctrl+arrows` move the focused column left/right (same workspace) or to the previous/next workspace
- `Super+Shift+Ctrl+arrows` move the focused column to the adjacent monitor
- `Super+PgUp/PgDn` cycle to the previous/next workspace
- `Super+Scroll` cycle workspaces
- `Super+F` toggle the focused column between 50% and 100% width
- `Super+R` cycle the focused column's width preset (25% → 50% → 75% → 100%)
- `Super+Ctrl+grave` pull any windows stuck on unmapped workspaces back to the current one

## Window Management

- `Super+Q` close, `Super+V` float, `Super+Ctrl+F` fullscreen
- `Super+arrows` focus direction, `Super+Shift+arrows` focus adjacent monitor
- Super-drag to move windows, Super-right-drag to resize

## Apps & Tools

- `Super+Return` terminal, `Super+Space` launcher, `Super+B` Firefox
- `Super+M` system monitor, `Super+Shift+F` file manager (Nemo)
- `Super+Tab` overview, `Super+Alt+Tab` cycle focus regions
- `Super+Alt+Return` layout primary action, `Super+Ctrl+Return` inspect window, `Super+Ctrl+Space` layout commands
- `Super+Ctrl+H` toggle HDR, `Super+Ctrl+Escape` reload config, `Ctrl+Alt+Del` logout

## Media & System

- `XF86AudioPlay/Stop/Prev/Next` — playback controls
- Volume and brightness OSD keys
- `Print` / `Ctrl+Print` / `Shift+Print` / `Ctrl+Shift+Print` — screenshots to clipboard + dated file in `~/Pictures/Screenshots/`
