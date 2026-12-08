# MNML for Omarchy

![MNML preview](preview.png)

MNML (minimal) is a quiet, dark charcoal-and-fog theme for Omarchy. Neutral matte charcoal surfaces keep chrome out of the way, soft fog-bone text stays crisp, and a muted silver accent marks focus without competing with the wallpaper. Natural mineral tones—moss green, alpenglow rust, dusk ochre, and slate blue—carry gently through the terminal colors.

Includes five high-resolution WebP minimalist wallpapers in `backgrounds/`. Cycle through them anytime with `Super + Ctrl + Space` (or `omarchy theme bg next`).

## Install

### From a Git repository (recommended)

Install directly with Omarchy (or paste `https://github.com/jpo/omarchy-mnml-theme` into **Install > Style > Theme** in the Omarchy menu):

```bash
omarchy theme install https://github.com/jpo/omarchy-mnml-theme.git
```

Omarchy automatically strips the `omarchy-` prefix and `-theme` suffix, installing the theme as **Mnml** (`~/.config/omarchy/themes/mnml`) and applying it immediately.

### Updating

To pull future updates for git-installed themes, run **Update > Extra Themes** in the menu or:

```bash
omarchy theme update
```

If MNML is currently active, run `omarchy theme refresh` (or re-select it in the theme picker) to regenerate app configs from any updated colors.

### Local installation

Symlink (or copy) this directory into `~/.config/omarchy/themes/mnml`, then apply it:

```bash
mkdir -p "$HOME/.config/omarchy/themes"
ln -s "$PWD" "$HOME/.config/omarchy/themes/mnml"
omarchy theme set mnml
```

## Structure

```text
.
├── backgrounds/
│   ├── 1-ridge-layers.webp      # 3840×2560 Layered alpine ridges in mist
│   ├── 2-valley-silhouette.webp # 3840×2560 Valley and mountain silhouette
│   ├── 3-alpine-mist.webp       # 3840×2560 Minimalist dark mountain scenery
│   ├── 4-fog-forest.webp        # 3840×2560 Fog-shrouded forest
│   └── 5-dusk-range.webp        # 3840×2560 Mountain range at sunset with trees
├── colors.toml                  # Omarchy 4 semantic palette + legacy ANSI keys
├── LICENSE
├── preview.png                  # 1920×1080 (16:9) desktop preview
└── README.md
```

Omarchy generates all app configurations (terminals, shell, Hyprland, Neovim, VS Code, btop, Chromium, etc.) dynamically from `colors.toml`, which also retains legacy numbered ANSI and selection keys for older Omarchy releases.

## Wallpaper Credits

All wallpapers are sourced from [Unsplash](https://unsplash.com) under the [Unsplash License](https://unsplash.com/license) and re-encoded to WebP:

- **`1-ridge-layers.webp`** — [Black and white mountains under white sky during daytime](https://unsplash.com/photos/black-and-white-mountains-under-white-sky-during-daytime-NuBvAE6VfSM) by [Tobias Rademacher](https://unsplash.com/@tobbes_rd) on Unsplash
- **`2-valley-silhouette.webp`** — [Silhouette of valley and mountain](https://unsplash.com/photos/silhouette-of-valley-and-mountain-phmgfNIITL8) by [Artem Bryzgalov](https://unsplash.com/@abrizgalov) on Unsplash
- **`3-alpine-mist.webp`** — [Mountain scenery](https://unsplash.com/photos/mountain-scenery-ds_W6kF3IoU) by [Fabrizio Conti](https://unsplash.com/@conti_photos) on Unsplash
- **`4-fog-forest.webp`** — [Fog shrouds a forest with autumn foliage](https://unsplash.com/photos/fog-shrouds-a-forest-with-autumn-foliage-jiXjQVzflvM) by [Slava Auchynnikau](https://unsplash.com/@auchynnikau) on Unsplash (exposure-graded for dark mode)
- **`5-dusk-range.webp`** — [Mountain range at sunset with trees](https://unsplash.com/photos/mountain-range-at-sunset-with-trees-9gJOtgWq3xA) by [Micah & Sammie Chaffin](https://unsplash.com/@micahandsammiechaffin) on Unsplash
