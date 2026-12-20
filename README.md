# After School Promise · 放学后的约定

A single-file visual novel (galgame-style) you can play in any browser — **no install, no server, no internet**.

一款纯前端 · 单文件的校园恋爱视觉小说：双击即玩，离线可玩，可直接部署到 GitHub Pages。

![cover](screenshots/cover.jpg)

> Final Project · Introduction to Computational Thinking, Fall 2026 · Xiamen University
> 提交截止：2026 年 12 月 25 日（周五）10:00

## Team · 团队

- 队长：张轩赫（Zhang Xuanhe）
- 队员：那嫣然（Na Yanran）、罗凯亮（Luo Kailiang）
- 分工：剧本 / 程序 / 美术 / 音乐（可按实际情况调整）

## Quick start · 两步开玩

1. Download this repository (**Code → Download ZIP**) and unzip it.
2. Double-click `index.html` — or run `play.bat` on Windows.

That's it. The game opens in your browser and shows a short control guide on first launch.

> Alternative local server: `python -m http.server 8000` in this folder, then open <http://localhost:8000>.

## Play online · 在线游玩

After deploying to GitHub Pages (see below), the game is available at:

```
https://sherlock-lge.github.io/after-school-promise/
```

To deploy: push this folder to a **public** GitHub repository → **Settings → Pages** → Source: `Deploy from a branch` → Branch: `main`, folder: `/ (root)` → **Save**. It goes live in about 1–2 minutes.

## Controls · 操作

| Action | Input |
| --- | --- |
| Advance dialogue | Click / Space / Enter |
| Pick a choice | Click it, or press its number key |
| Skip (hold) | `Ctrl`, or the HUD「快进」button |
| Auto play | `A` / HUD「自动」 |
| Backlog | `H` / HUD「回顾」 |
| Save / Load | `S` / `L` |
| Fullscreen | HUD「全屏」 |
| Close panels | `Esc` |

In the campus map: click a place to visit it · 「前往天台赴约」continues the story · 「从校门回家」ends early. The title menu's 「校园漫步」opens a free-roam mode with time/weather switching (morning/afternoon/dusk/night · clear/rain/snow).

Settings (文字速度 / 音乐音量 / 音效音量 / 打字音效 / 自动播放) are saved per browser.

## Features · 功能

- **Story**: 3 heroines, 16 endings (Good / Bad / TRUE / Solo / Explore / Epilogue), a hidden character, a graduation epilogue chapter, and a day-3 **campus explore** segment.
- **Campus exploration**: a map with 17 places (classroom, library, cafe, gym, music room, riverside, festival…) with weather/time states; plus a free **Campus Stroll (校园漫步)** mode from the title menu.
- **Random encounters**: while strolling, heroines may bump into you (35% per place) with short chats; 10 encounters unlock the 🍀 achievement.
- **Hidden memories**: finish every hotspot in a place and a ✦ pin appears — 17 places each hide a short memory scene tied to the main story. Once found, the pin becomes 「✦ 重温」so you can replay it anytime.
- **Robust saves**: snapshots keep the current track and roam state, so loading resumes right where you left off — even mid-stroll on the campus map.
- **Galgame systems**: title screen, typewriter text, numbered choices, 6 save slots with live thumbnails, backlog, auto and skip modes that pause under panels or a hidden tab, fullscreen, first-run guide.
- **Music**: 9 piano-style scene loops synthesized live with a hammer-strike model (saw voices + falling lowpass), string pads, plucked bass and music-box accents; a music box with 12 tracks and instant no-overlap switching.
- **Sound design**: 15+ synthesized SFX (paper, school bell, door, wind, footsteps, heartbeat, birds, train, street ambience, soft typing blips, poke sounds…) with separate volume sliders.
- **Cinematic presentation**: 4K backgrounds (3840×2160, all embedded), high-res sprites, cross-faded scenes with slow camera drift, breathing sprites, talk bobs, emote bubbles, confession close-ups, per-scene particles (sakura / golden sakura / stars / fireflies / rain / dust / cursor petal trail), and full-screen ending walk-ins.
- **Interactions**: tap a heroine — she bounces, emotes and sparkles (unlocks a hidden achievement).
- **Collections**: 16-ending gallery, 4 replayable confession scenes, 15 achievements, a hidden「？？？」thank-you page after all endings, affection meters.

## Under the hood · 技术实现

- Plain **HTML + CSS + JavaScript**, zero dependencies. Everything (sprites, backgrounds, music, SFX) lives inside `index.html`.
- The story is a command stream (`label / say / choice / if / ending`) interpreted by a small engine.
- Saves are snapshots (background, sprites, variables) stored in `localStorage`.
- Music and sound effects are generated at runtime with the Web Audio API; scenes include short real-song cues and credit videos.
- `build.js` applies 130+ scripted rules to the source and writes `index.html`; `smoke.js` runs a jsdom playthrough (title → ending, 20+ assertions) plus instrumented audio tests.

```bash
# optional: rebuild from a custom source
node build.js
# optional: run the automated playthrough test
node smoke.js
```

> The shipped `index.html` is fully readable — no build step is required to play.

## Project structure · 目录

```
after-school-promise/
├── index.html        # the entire game (play this)
├── README.md         # this file
├── LICENSE           # MIT
├── play.bat          # one-click launcher (Windows)
└── screenshots/      # cover, cast, ending, gallery
```

## License · 许可

MIT License — see [LICENSE](LICENSE). Art uses AI-generated placeholder images; music and SFX are original Web Audio synthesis. For learning and coursework use.

## Credits · 说明

- Character art and backgrounds: AI-generated placeholders, harmonized and upscaled with a custom Python pipeline.
- Music & SFX: original, generated in real time by the game itself (plus embedded scene songs and credit videos).
- Built with native web technologies only.
