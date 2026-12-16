<div align="center">

<img src="docs/preview.jpg" alt="Moonlit Timberline theme in T3 Code: a snowy night forest with a moon, lit cabins and falling snow behind the chat" width="100%">

### A snowy night-forest lodge for T3 Code. Soft and easy on the eyes, but still high contrast.

![T3 Code theme](https://img.shields.io/badge/T3_Code-theme-8fa6c4?style=flat-square)
![dark](https://img.shields.io/badge/appearance-dark-101317?style=flat-square&labelColor=2a2e35)
![idle repaints](https://img.shields.io/badge/idle_repaints-0-8fa6c4?style=flat-square&labelColor=2a2e35)
![no blur](https://img.shields.io/badge/text_glow_%2F_blur-none-2a2e35?style=flat-square)
![MIT code](https://img.shields.io/badge/code-MIT-8fa6c4?style=flat-square)

Made by **[@ArcticSlayy](https://github.com/ArcticSlayy)**

</div>

---

**Moonlit Timberline** (theme id `timberline-glow`) is a dark theme for the T3 Code desktop app. A moonlit pine valley sits behind the chat: cabins with warm lit windows, chimney smoke, slow mist, falling snow with the odd wind gust, twinkling stars, a cloud drifting across the moon, now and then a shooting star, and someone walking the lantern trail down to the cabin. When T3 is waiting for your answer, the cabin's porch light comes on.

It's designed for long sessions and for astigmatism:

- No pure white text, and no glow or blur on text.
- Large type, with body text at 7.6:1 contrast or better across tested window sizes.
- Clear, distinct colours for working, waiting, input and done.
- Every animation is opacity or transform only, so when idle the window makes **0 repaints**.

The preview above comes from a test page. Its project and thread names are made up.

## Install

### One line

Windows (PowerShell)

```powershell
irm https://raw.githubusercontent.com/ArcticSlayy/moonlit-timberline/main/install.ps1 | iex
```

macOS / Linux

```sh
curl -fsSL https://raw.githubusercontent.com/ArcticSlayy/moonlit-timberline/main/install.sh | bash
```

Both scripts copy `timberline-glow.json` and `timberline-glow.jpg` into T3 Code's themes folder. If an existing copy is different, they back it up with a timestamp first, and they never delete anything.

### By hand

Copy both files from `theme/` into the themes folder and keep their names. The photo must be named after the theme id.

| OS | Themes folder |
|---|---|
| Windows | `%USERPROFILE%\.t3\userdata\themes\` |
| macOS / Linux | `~/.t3/userdata/themes/` |

If `T3CODE_HOME` is set, use `$T3CODE_HOME/userdata/themes/` instead.

> **Don't use Settings → Add theme.** Themes imported there don't get their background photo.

### Then pick it

In T3 Code, open **Settings → Appearance**. Under **Themes**, pick **Moonlit Timberline** and set the colour scheme to **Dark**.

## Or ask your T3 agent

```text
Install the Moonlit Timberline theme from https://github.com/ArcticSlayy/moonlit-timberline.
Copy theme/timberline-glow.json and theme/timberline-glow.jpg from the main branch into my
T3 Code themes folder (~/.t3/userdata/themes/, or $T3CODE_HOME/userdata/themes/ if set),
keeping the file names. Then switch T3 Code to the timberline-glow theme in dark mode.
```

## Customize

- Keep the `css` string under 100,000 characters and free of backslashes. T3 drops declarations that contain backslashes.
- Animate only `opacity` and `transform`, and never put `!important` on a property that a keyframe animates.
- Lower the motion with your OS **reduce motion** setting. The theme respects it.

## Licence

The CSS, JSON and install scripts are MIT licensed. The background photo is not covered; see [theme/ART-NOTICE.md](theme/ART-NOTICE.md).
