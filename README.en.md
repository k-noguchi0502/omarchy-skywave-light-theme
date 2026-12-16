# Skywave Light

[日本語](README.md) · English

Skywave Light is a light theme for [Omarchy](https://omarchy.org/) with navy text and sky-blue accents on a white background. It includes ten wallpapers, both still and animated.

[Skywave Dark](https://github.com/k-noguchi0502/omarchy-skywave-dark-theme/blob/main/README.en.md) · [Skywave Icons](https://github.com/k-noguchi0502/omarchy-skywave-icons/blob/main/README.en.md)

![Skywave Light desktop](preview.png)

## Installation

Designed for Omarchy 4.6.1. The command below installs and applies the theme. If you've customized an existing installation, back up `~/.config/omarchy/themes/skywave-light` first.

```sh
omarchy theme install https://github.com/k-noguchi0502/omarchy-skywave-light-theme.git
```

To switch back to Skywave Light after installation, run `omarchy theme set skywave-light`. The icon pack is optional and installs separately.

## Wallpapers

![Ten Skywave Light wallpapers, in order from left to right, starting at the top](wallpapers.jpg)

Run `omarchy theme bg-switcher` to choose a wallpaper or `omarchy theme bg next` to cycle to the next one. Skywave Dark uses the same order.

| Wallpaper | Description |
| --- | --- |
| Omarchy Wave | A 3.2-second intro followed by a 4K still |
| Omarchy Wave Motion | Waves move in opposite corners (4K video, 40 seconds) |
| Omarchy Wave Logo | The letters rise and fall as bands of color flow across the logo (4K video, 40 seconds) |
| Tidal | A 6.5-second intro followed by a 12-second loop |
| Glass Orbit | Translucent glass spheres (4K still) |
| Blue Silk | Pale blue curves on a white background (still) |
| Sky Current | Flowing strands of light (2560 × 1440 video, 20 seconds) |
| Blue Swell | Blue waves and sea spray (4K still) |
| Moonlit Lake | Reflections ripple across the lake (2560 × 1440 video, 20 seconds) |
| Misty Peaks | Misty mountain ridges and evergreen forests (4K still) |

Omarchy's settings control whether intros play. The wallpapers are in [`backgrounds/`](backgrounds/), with matching clips in the `intros/` and `loops/` subdirectories.

## Credits

Omarchy Wave uses the [Omarchy wordmark](https://omarchy.jp/brand/omarchy-wordmark.svg). Tidal adapts the White theme's video with a light blue palette. Blue Silk uses `04-elegant-blue-wave.webp` from the Lupine theme.

[License for assets derived from Omarchy](LICENSE-Omarchy)
