# Cassis

![Version](https://img.shields.io/badge/version-1.0.0-blue)

A dark violet theme for Omarchy — a cool near-black ground, one accent, eight hues solved to equal
contrast, and four night-sky backgrounds.

![Cassis](preview.png)

## Install

```bash
omarchy theme install https://github.com/aclayton/omarchy-theme-cassis.git
omarchy theme set cassis
```

Then `omarchy theme bg next` cycles the four backgrounds; `1-violet-night` is the default.

## What it colours

The theme is one file — `colors.toml`. Omarchy generates every app's colours from it: the terminals
(foot, alacritty, kitty, ghostty), btop, Hyprland's borders, Neovim, helix, VS Code, the shell and
its bar, gum, the login screen and boot splash, and the keyboard backlight. This repository ships no
generated files, so nothing in it overrides what the generator writes.

## Palette

| role | value | | role | value |
|---|---|---|---|---|
| accent | `#b287e3` | | ink | `#e9e6f2` |
| selection | `#3a3352` | | dim ink | `#837c9a` |
| muted | `#6b6480` | | brighter ink | `#c8c3d6` |
| page | `#0b0910` | | brightest ink | `#f7f6fa` |
| one step down | `#08060c` | | band / surface | `#141120` |
| two steps down | `#050406` | | | |

| hue | value | bright | |
|---|---|---|---|
| red | `#e48572` | `#eeb1a5` | |
| orange | `#e68c33` | | |
| yellow | `#eabe2e` | `#f0d066` | |
| green | `#4ccd91` | `#7cdaae` | |
| cyan | `#6fd0c4` | `#9fe0d8` | |
| blue | `#7a9ae6` | `#aec1ef` | |
| magenta | `#df81a0` | `#ecb1c5` | |
| brown | `#8f755b` | | |

## Notes

- **Dark only.** There is no light companion in this repository.
- **Contrast, measured on the page:** ink 16.1:1, every hue at 5.0:1 or better, and the dimmest text
  step at 3.5:1 — so nothing in the theme is decoration you cannot read.
- **`selection` uses the third surface step deliberately.** The first two sit only 1.17 and 1.36
  above the background, which reads as no selection at all; this one sits at 1.67, on par with what
  the stock themes use (1.8).
- **The backgrounds are photographs, not generated.** Each was resized, and every one's top band
  measures 6–40 of 255, dark enough that the bar and the clock read over it.
- **Installing from a repository is safe here.** Omarchy ignores any `*.lua` and terminal config
  inside a cloned theme, because it regenerates them from `colors.toml`; this repository ships none
  of them by design.

## Backgrounds

| file | source | uploader |
|---|---|---|
| `1-violet-night.jpg` | [wallhaven.cc/w/6qywjl](https://wallhaven.cc/w/6qywjl) | Sam50 |
| `2-ridge-dusk.jpg` | [wallhaven.cc/w/4787xy](https://wallhaven.cc/w/4787xy) | maharaj |
| `3-star-treeline.jpg` | [wallhaven.cc/w/48qwlj](https://wallhaven.cc/w/48qwlj) | microcosmos |
| `4-nebula.jpg` | [wallhaven.cc/w/m3jme8](https://wallhaven.cc/w/m3jme8) | mrkotyuk |

The background images are third-party photographs, redistributed here with attribution to their
uploaders on Wallhaven. They are **not** covered by the licence below.

## Requirements

- Omarchy (tested on 4.6.1).

## Licence

MIT — see [LICENSE](LICENSE). It covers `colors.toml` and this file; it does not cover the
backgrounds.
