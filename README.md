<div align="center">

<img src="docs/demo.webp" alt="Moonlit Timberline theme in T3 Code, animated: a night train crosses a stone viaduct while a campfire flickers beside a snowed-in cabin, two deer graze, and snow falls behind the chat" width="100%">

### A snowy night valley for T3 Code, with a cabin, a campfire and the last train. Soft on the eyes, still high contrast.

![T3 Code theme](https://img.shields.io/badge/T3_Code-theme-8fa6c4?style=flat-square)
![dark](https://img.shields.io/badge/appearance-dark-101317?style=flat-square&labelColor=2a2e35)
![idle repaints](https://img.shields.io/badge/idle_repaints-0-8fa6c4?style=flat-square&labelColor=2a2e35)
![no blur](https://img.shields.io/badge/text_glow_%2F_blur-none-2a2e35?style=flat-square)
![MIT code](https://img.shields.io/badge/code-MIT-8fa6c4?style=flat-square)

Made by **[@ArcticSlayy](https://github.com/ArcticSlayy)**

</div>

---

**Moonlit Timberline** (theme id `timberline-glow`) is a dark theme for the T3 Code desktop app. Behind the chat is a moonlit valley at night, and it is alive:

- A weathered cabin with lit windows, chimney smoke and a campfire that flickers on the snow.
- Two deer by the fire that browse, lift their heads and flick their ears.
- A train that crosses the stone viaduct every 3 minutes, with its lights reflected in the pool below.
- Snow falling in two depths, thinning out before it reaches the reading column.

It's designed for long sessions and for astigmatism:

- No pure white text, and no glow or blur on text.
- Large type. A soft dark band sits behind the reading column, so body text measures at least 9.8:1 over the photo and muted text at least 7:1, at every window width tested.
- A sidebar you can read at a glance: threads that need you get a solid badge and a tinted row, running threads stay quiet, and finished ones get a green tick.
- Diffs with tinted rows for added and removed lines, and comments lifted from about 3:1 to at least 6:1 on those rows (about 4:1 on highlighted words).
- Tables on a dark panel, clearly spaced headings and lists, and quotes that sit next to your comments on them.
- Small labels on the Settings, Usage and Pull requests pages are raised to 13px, and the permission menu shows names beside its icons.

It's also built to stay light while it runs:

- The background is a still photo (about 150 KB). The moving parts are tiny looping images that update about 17 times a second. **The scene moves while your mouse is over T3 Code and holds still when it leaves**, so it costs almost nothing while you work in another app.
- Idle cost, measured in T3 Code's own interface on the test PC (sample threads, headless Chrome): about 11% of one processor core while the scene moves, about 5% while it holds still, and about 4% with no theme. With an agent running in the open thread: about 19%, 14% and 12%.
- Typing stays light: restyling while typing one sentence takes about 14 ms in total, down from about 160 ms in earlier versions (about 3 ms with no theme).
- Your OS **reduce motion** setting stops the fire, smoke, deer, train and falling snow.

The animation above comes from a test page. Its project and thread names are made up.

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

Both scripts copy `timberline-glow.json` and `timberline-glow.webp` into T3 Code's themes folder. If an existing copy is different, they back it up with a timestamp first. An older `timberline-glow.jpg` from a previous version is renamed to a backup so the new photo is used. Nothing is deleted.

### By hand

Copy both files from `theme/` into the themes folder and keep their names. The photo must be named after the theme id. If you have an older `timberline-glow.jpg` there, move it out.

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
Copy theme/timberline-glow.json and theme/timberline-glow.webp from the main branch into my
T3 Code themes folder (~/.t3/userdata/themes/, or $T3CODE_HOME/userdata/themes/ if set),
keeping the file names. Then switch T3 Code to the timberline-glow theme in dark mode.
```

## Customize

- Keep the `css` string under 100,000 characters and free of backslashes. T3 drops declarations that contain backslashes.
- Keep every moving image on the same 60 ms step. Images that update at different moments make the app draw more frames.
- The moving pieces are positioned for this photo. If you swap the photo, remove the image layers in the `[data-workspace-area$=n]::before` rule, or the fire and train will float over your image.

## Licence

The CSS, JSON and install scripts are MIT licensed. The background art has its own note; see [theme/ART-NOTICE.md](theme/ART-NOTICE.md).
