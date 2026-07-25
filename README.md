# fastfetch

## Overview

Configuration for [fastfetch](https://github.com/fastfetch-cli/fastfetch), the system information display. It renders the Imperator crest (`assets/ziegler.png`) inline through the kitty graphics protocol, next to two banner-headed sections — **SYSTEM** and **HARDWARE** — closed by a dim status footer.

## Design Philosophy

- **Two labelled sections, not one flat list.** Modules are grouped by what they describe — software identity (OS, kernel, packages, shell, WM, terminal) versus the machine underneath (CPU, GPU, memory, disk, battery) — and each group is introduced by a Powerline banner. A flat list forces the reader to scan every line; a labelled group lets them jump.
- **Banners as tags, not headings.** Each header is a filled Powerline tag — arrow cap in (`U+E0B2`), arrow cap out (`U+E0B0`) — with Deep Void text on the section color. SYSTEM takes Golden Signal `#FFD700`, HARDWARE takes Solar Flare `#F0B030`: both warm, separated by luminance rather than hue, because a cool accent reads as foreign against this palette.
- **One color, one glyph range for the whole icon column.** Every icon is Amber Pulse `#C8960C` — the color the Pac-Man ghost wears — and every icon is drawn from the Nerd Font Material Design range (`U+F0000`+). The color rule is aesthetic; the range rule is mechanical: glyphs from different Nerd Font ranges have different advance widths, so mixing a Font Awesome icon into a Material Design banner made the two section titles pad unevenly. One range keeps every tag and every key symmetric for free.
- **Inline image over ASCII art.** `"type": "kitty"` renders a real PNG through kitty's graphics protocol rather than an ASCII distro logo — personal branding over portability, accepting that the logo degrades to a text logo in other terminals.
- **No ANSI color ring.** The palette swatch strip fastfetch offers by default is omitted: it displays the terminal's palette, not the system, and adds a row of noise to an otherwise information-dense block.

## Key Features

- Pac-Man ghost (`󰊠`) as the package-manager icon — pacman, literally — and its Amber Pulse is the color the whole icon column borrows.
- Section banners drawn with truecolor SGR escapes embedded directly in the module `format`, giving per-glyph control that fastfetch's own color options cannot express.
- A two-tone key column: Amber Pulse icon, Old Gold label.
- Values aligned to a fixed 13-cell key gutter (`display.key.width`), so every value starts at the same column regardless of label length.
- Status footer built from a `command` module: real uptime (abbreviated to `35m`) and host name, wrapped in the Dune-flavored `10191 A.G.` framing.
- Trimmed value formats — CPU without its vendor boilerplate or clock, GPU without its bus type, disk without its filesystem, sizes to one decimal — because the section banner already supplies the context those suffixes were carrying, and every column saved goes to the crest.

## Configuration Breakdown

| Key path | Responsibility | Impact |
|---|---|---|
| `logo` | PNG source, kitty rendering, size, padding | Explicit `width`/`height` (26x13 cells) size the crest to the slack the text block leaves; `padding.top` (3) centers it vertically against the 20-line block |
| `display.key.width` | Key gutter width (13) | Keeps values aligned; must clear the longest key (`󰊠 PACKAGES`, 11 cells) with room for the separator, or labels collide with their values |
| `display.color` | Global label (`keys`) and value (`output`) colors | Icon color is an inline escape *inside* each key and overrides this locally |
| `modules[].custom` (×3) | The two section banners and the title rule | Pure presentation — these emit literal escape sequences, they query nothing |
| `modules[]` SYSTEM group | OS, kernel, packages, shell, WM, terminal | Software identity |
| `modules[]` HARDWARE group | CPU, GPU, memory, disk, battery | Physical machine |
| `modules[].command` (CPU, footer) | The trimmed CPU string and the uptime/host footer, both via `/bin/sh` | The two modules that shell out. `cpu` cannot strip the vendor boilerplate from `{name}`, and `uptime` exposes no host name — neither is reachable through fastfetch's own options |

## Dependencies

- `fastfetch` ≥ 2.66 (`display.key.width` and the `command` module's `shell` option are assumed)
- `kitty` — required for the logo to render as an image; other terminals fall back to a text logo automatically
- A Nerd Font — supplies both the module icons and the `U+E0B2`/`U+E0B0` Powerline caps the banners are made of. Without one, the banners render as tofu boxes.
- `assets/ziegler.png`, deployed alongside `config.jsonc`

## Usage

Deployed to `~/.config/fastfetch/`, including `assets/`. Invoked as `fastfetch`; the config is read on every invocation.

## Customization

- **Section colors**: the two `custom` banner modules. Each embeds its color three times (cap in, body background, cap out) — all three must change together.
- **Modules shown/order**: add or move entries within either group. Keep a `"break"` between the groups; that blank line is what makes the banners read as headers rather than as rows.
- **Icons**: the `key` of each module, between the color escape and the label. Keep new ones in the Material Design range and in Amber Pulse — mixing ranges breaks the column's spacing, mixing colors breaks its read.
- **Footer**: the `command` module's `text`. Keep it under the width budget — it was the widest line in the block before the `seat:` label came off.

## Notes

- **The block is sized to fit 66 columns, and that budget is load-bearing.** The window it targets is 67 columns wide: at 68 the widest line (`󰋊 DISK  47.4 GiB / 234.5 GiB (20%)`, 38 cells) wraps, and the wrapped remainder lands under the crest, which is what the "logo overlapping the text" bug always was. The 28-cell logo gutter plus that 38-cell line is the whole width. Three decisions exist purely to buy the crest room: the CPU name is stripped of its `Intel(R) Core(TM)` boilerplate, sizes print to one decimal (`display.size.ndigits`), and the footer dropped its `seat:` label. Undo any of them, or widen the logo, and the wrapping returns.

- **The escape sequences must stay written as the literal `\u001b`, never as a raw `0x1B` byte.** A raw ESC is an invalid control character inside a JSON string and fastfetch refuses to parse the file (`unexpected control character in string`). Editors that "helpfully" resolve the escape on save will silently break the config — a caveat that applies every time this file is edited.
- The icon color is an inline escape rather than fastfetch's `color` option because that option paints the entire key, icon and label alike; the two-tone key (Amber Pulse icon, Old Gold label) is only reachable inline.
- The built-in `separator` module is locked to the title's width, which is why the rule under `ziegler@Landsraad` is a `custom` module with a fixed-length run of `─` instead.
- Logo rendering silently degrades to a text logo outside kitty. This is expected, not a bug — but it means the crest never appears in, e.g., a Konsole session.
- Two `command` modules (CPU, footer) fork a shell on every run. That is a real departure from fastfetch's no-subprocess default, taken because neither the stripped CPU name nor a footer carrying the host name is expressible in fastfetch's own format strings. The cost is a fraction of a millisecond.
