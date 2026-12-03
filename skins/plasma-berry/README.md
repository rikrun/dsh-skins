# Plasma Berry · Midnight Galaxy (电浆果 · 午夜银河)

[English](README.md) | [中文](README.zh.md)

A dark-only dsh skin built on a **video background**: a dark starry galaxy with a
chalk-drawn black hole at its heart. For most of its two-minute cycle the sky is
empty and the hole simply gazes back; near the end of every loop a girl made of
berry light appears, dances, condenses into a cyan orb and collapses — then the
loop restarts and the sky is empty again. The chrome is drawn as **midnight glass
over the galaxy**: translucent purple-black surfaces, a 1px violet hairline,
magenta marking selection and cyan marking focus.

The girl is **Plasma Berry (电浆果)**, an original character of the author's
*Plasma Berry Project* (电浆果企划), © 2026 rikrun — all rights reserved by the
author. No third-party characters or works appear anywhere in this skin.

## What it is

- **Pure assets**: `skin.json` (v2 manifest) + `skin.css` (full token remap,
  143 tokens) + `patches.css` (L3 free selectors) + one video + one poster
  still. No package.json, no build step, no hooks.
- **A video background** (`backgroundMedia.type = "video"`): `cycle.mp4`, a
  120.0 s seamless-ordered loop, 1216×704, 24 fps, yuv420p, ~740 kbps, 11 MB.
- **Dark only**: the same midnight palette is declared for light and dark, and
  `preview/light.jpg` / `preview/dark.jpg` are the same bytes — the skin keeps
  one appearance whichever theme the system asks for.

## The story the loop tells

| moment in the 120 s cycle | what happens |
| --- | --- |
| 0–~97 s | starfield drift, black hole breathing — no character on screen |
| ~97–100 s | Plasma Berry appears and dances |
| ~101 s | she condenses into a cyan orb — the brightest frame of the loop |
| ~110 s | the orb collapses in a cyan flash |
| ~110–120 s | the sky settles back to the empty galaxy and the loop restarts |

With `prefers-reduced-motion`, the host swaps the video for the fallback poster
`hero.png` (3840×2304 still of the same scene) declared in `patches.css`.

## Palette

The palette is **sealed**: every value was sampled from the approved artwork and
nothing was invented for the UI.

| role | value | where it came from |
| --- | --- | --- |
| night | `#05040D` | the bottom of the sky behind the stars |
| deep → mid purple | `#2B2158` → `#453A85` | the midnight-purple ramp of the galaxy |
| berry magenta | `#E14EC0` | the girl's own light — reserved for selection |
| cyan | `#35E0E8` | the orb — reserved for focus and brand state |
| indigo | `#6A6CF0` | the nebula body |
| ink | `#F4F2FF` | starlight, body text |

Secondary states (danger/success/warning and friends) reuse the artwork's own
accents (`#EF76D3` `#8B8DF5` `#A5A7FF` `#EF5A7A` `#46D5A3` `#F0B263`).

## How the night is layered

- **Background** — the video sits full-bleed behind everything; the declared
  `scrim` is a near-uniform 10–22 % midnight veil so text stays readable over
  the starfield without crushing it. `patches.css` compensates with
  `filter: brightness(1.5) saturate(1.12)` on the video element, tuned against
  composited screenshots rather than by eye.
- **Glass** — panels, sidebar, header, composer and right dock are translucent
  `#05040D`-family fills (`bg-base` is `#05040D66`) with light backdrop blur and
  1px violet hairlines, so the galaxy keeps moving behind the UI.
- **State** — the selected session row carries a magenta bar, the new-session
  button glows, the composer answers focus with a brand-cyan ring. Magenta is
  selection, cyan is focus; neither is used as decoration.

## Provenance

All artwork is the author's own. The source footage comes from the author's
private material library and was animated and composited with the author's own
AI pipeline (Krea image-to-video); the poster is derived from the author's own
chalk card artwork (text removed, upscaled). `NOTICE` states this in full and
`LICENSE` carries the license text.

## License

The skin engineering (`skin.json` / `skin.css` / `patches.css`, the palette and
every layering rule) and every shipped asset are the author's original work,
released under [CC BY-NC-ND 4.0](LICENSE) — attribution required,
non-commercial, no derivatives. The character Plasma Berry remains © 2026
rikrun · Plasma Berry Project.
