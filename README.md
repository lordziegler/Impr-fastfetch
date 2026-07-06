# fastfetch

## Overview

Configuration for [fastfetch](https://github.com/fastfetch-cli/fastfetch), the system information display, rendering a custom PNG logo inline via the kitty graphics protocol alongside a curated, icon-prefixed module list.

## Design Philosophy

- **Inline image over ASCII art.** `"type": "kitty"` renders a real PNG logo using kitty's graphics protocol rather than an ASCII-art distro logo — a deliberate choice favoring photographic/personal branding fidelity over portability, accepting that the logo silently falls back to text in non-kitty terminals.
- **Curated module list, not the exhaustive default set.** Only nine modules are shown (title, OS, kernel, packages, shell, WM, theme, terminal, memory) plus a color ring — fastfetch's fuller default output (CPU, GPU, disk, uptime, resolution, etc.) is deliberately trimmed to what's considered signal for a quick glance.
- **One hardcoded accent color, not palette-driven.** `display.color.keys` is set to `#C84830` (Plasma Red) directly rather than pulled from the active terminal palette — an intentional exception, documented explicitly, rather than an oversight.

## Key Features

- Kitty-graphics-protocol inline logo with configurable height/padding for alignment against the text block.
- Amber hierarchy in the title module: muted (`at`) → warm (`host`) → full-intensity gold (`user`), reflecting the same luminance-signals-importance rule used throughout the ricing.
- Colored percentage indicators (`"percent": { "type": 9 }`) for any module reporting a percentage value.
- Nerd Font icon prefix per module (`` OS, `` kernel, `` packages, `` shell, `` WM, `` theme, `` terminal, `` memory).

## Configuration Breakdown

| Key path | Responsibility | Impact |
|---|---|---|
| `logo` | Image source path, rendering type (`kitty`), height, top padding | Controls the inline logo entirely; `type: kitty` is what makes this dependent on running inside an actual kitty window |
| `display.percent`, `display.separator`, `display.color.keys` | Global display formatting — percent styling, key/value separator string, key label color | `color.keys` is the one hardcoded (non-palette) color in the whole config |
| `modules[].title` | Username/hostname/at-symbol coloring | Three-tier amber intensity gradient reflecting relative importance (`at` dimmest, `user` brightest) |
| `modules[]` (remaining entries) | The curated info list itself, each with an icon `key` | Order here is display order; anything not listed simply doesn't appear |

## Dependencies

- `fastfetch` (tested on 2.x)
- `kitty` — required for the logo to render as an image; other terminals fall back to fastfetch's default text-logo behavior automatically
- A PNG image at the path configured in `logo.source` (not included in this repo — user-supplied)
- A Nerd Font for the module icon glyphs

## Usage

Deployed to `~/.config/fastfetch/`. Invoked directly as `fastfetch` in a terminal (commonly on shell startup or manually) — reads `config.jsonc` on every invocation, no daemon or persistent state involved.

## Customization

- **Logo image**: `logo.source` — replace with any PNG; adjust `logo.height`/`logo.padding.top` to match its aspect ratio.
- **Modules shown/order**: the `modules` array — add, remove, or reorder module objects; each supports its own `key`/`color` overrides.
- **Accent color**: `display.color.keys` — currently hardcoded to `#C84830`, independent of the active terminal ANSI palette.

## Performance Considerations

- fastfetch is a short-lived, one-shot process — no persistent resource usage; its own startup cost is what's being measured, not an ongoing cost.
- Kitty-graphics-protocol image rendering has a marginal decode/transmit cost proportional to the logo image's file size and pixel dimensions — using a very large source PNG unnecessarily increases this cost for no visual benefit if `logo.height` scales it down anyway.

## Notes

- **`logo.source` is user-specific and not portable as shipped** (`~/Pictures/wallpaper/ziegler.png`) — this path must be replaced with the deploying user's own image before fastfetch will find a logo to render; without a valid path, fastfetch either shows a broken-image state or falls back to a generic logo depending on version.
- Logo rendering silently degrades to a text logo outside kitty — this is expected behavior, not a bug, but means the configured PNG will never appear in, e.g., a Konsole or GNOME Terminal session.
- `display.color.keys`'s hardcoded `#C84830` will not track future edits to the terminal's ANSI palette (e.g. `kitty/Imperator.conf`) — a deliberate exception to the palette-single-source-of-truth pattern used elsewhere in this repo.
