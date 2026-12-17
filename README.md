# River Raid (single-file HTML edition)

A playable, endless River Raid for the browser, written as **one self-contained HTML file**. No build step, no dependencies, no server: open the file and fly.

Fly a jet up a scrolling river, shoot helicopters and ships, refuel over fuel tanks, split around islands, and blast through the gate at the end of every zone.

> **Author:** Mohammad Kadkhodaei
> **In tribute to Carol Shaw**, creator of the original *River Raid* (Activision, 1982).

---

## Contents

- [Quick start](#quick-start)
- [Controls](#controls)
- [How to play](#how-to-play)
- [What we added](#what-we-added)
- [How it works](#how-it-works)
- [Saved data](#saved-data)
- [Project structure](#project-structure)
- [Publishing on GitHub Pages](#publishing-on-github-pages)
- [Known limitations](#known-limitations)
- [Built with](#built-with)
- [Credits](#credits)

---

## Quick start

1. Download `river_raid.html`.
2. Open it in any modern browser (Chrome, Edge, Firefox, Safari).
3. Press **Space** to start.

Sound turns on after your first key press, because browsers block audio until you interact with the page.

## Controls

| Key | Action |
|---|---|
| ← / → | Steer left / right |
| ↑ / ↓ | Fly faster / slower (the river scrolls faster / slower) |
| Space | Shoot (one bullet on screen at a time) |
| B | Bomb: destroys every enemy on screen |
| H | Horn (just for fun) |
| P | Pause / resume |
| M | Mute / unmute |
| I | Immortal mode on / off |
| S | Save now (the game also autosaves) |
| C | Continue a saved game (title screen) |

## How to play

- You fly at the bottom of the screen while the river scrolls past.
- **Shoot** helicopters (60 points) and ships (40 points). Fuel tanks can also be shot (80 points) if you don't need them.
- **Refuel** by flying over a fuel tank. The tank is drawn as four stacked pink and white blocks spelling F-U-E-L.
- **Avoid** the green banks, islands and enemies. Touching one costs a life (unless immortal mode is on).
- Normal mode gives you **3 lives**. Running out of fuel also costs a life.
- The game is **endless**. There is no final level: your goal is distance, score and your best score.

## What we added

The game logic follows the classic River Raid rules, plus these ideas that are new in this edition:

### 1. Split paths (islands)
About two thirds of the wide river sections now contain an **island** with a tree on it. The river splits into a left and a right lane, and you choose which one to take. Island edges taper at 45° so you can always steer around them, and bullets stop when they hit one. Enemies and fuel tanks spawn in either lane, so the choice matters.

### 2. Zone gates
At the end of every zone (every 10 km of travel) a **road-and-bridge gate** crosses the river. When it reaches the middle of the screen the scrolling stops and a message tells you to shoot it. It takes **3 hits** and visibly cracks. When it breaks you get **+500 points and a free bomb**, and the river moves again. While you wait, fuel drains at half rate, and nothing new spawns near the gate.

### 3. Zones with new colors
Each zone changes the palette of the water and banks (blue, teal, purple, night). The current zone number is shown on the HUD.

### 4. Rising difficulty
As zones pass, enemies spawn more often (spawn gaps shrink by 7% per zone, down to 45% of the original gap) and a larger share of them move sideways (from 40% up to 85%).

### 5. Bombs
Press **B** to destroy all enemies on screen. You start with 1 bomb, earn one every 500 points and one for every gate you open, and can hold up to 5.

### 6. Immortal mode (on by default)
You cannot die: banks and islands just push you along, ramming an enemy destroys it, and fuel never runs out. Press **I** to switch back to classic 3-life play. Your choice is remembered.

### 7. Save state
The game autosaves while you play and when you leave the tab. Press **S** to save immediately and **C** on the title screen to continue. The best score is saved too.

### 8. Fuel tank redesign
The fuel tank is drawn in code, in the style of the Atari original: alternating pink and white blocks with blue letters.

### 9. Extra sound
- Looping **refuel** sound while you fly over a tank (and a "tank full" chime in normal mode).
- A synthesized **horn** (H key), made with the Web Audio API from two sawtooth tones, so it needs no sound file.

### 10. Single-file packaging
All sprites and sounds are embedded in the HTML as base64, so the whole game is one file of about 260 KB.

## How it works

Everything lives in one `<script>` block in `river_raid.html`.

- **Canvas and loop:** an 800 × 600 `<canvas>`, drawn with `requestAnimationFrame`. Game logic runs on a **fixed 30 FPS timestep** with an accumulator, so it plays the same on fast and slow displays.
- **River:** the `River` class stores the course as a list of straight pieces (wide stretch, 45° ramp, narrow channel, ramp, wide stretch, and so on) in world coordinates. Screen row `y` shows world position `travel + 600 - y`, so the course scrolls as you fly. It is generated ahead of the player and trimmed behind. The banks are drawn as polygons; islands are drawn the same way, with a tree sprite on top.
- **Lanes:** to spawn objects around islands, `lanes()` returns the free water intervals for a band of rows (the full river, or the left and right side of an island).
- **Entities:** helicopters, ships, fuel tanks, props, bullets and explosions are small objects with a position and a collision box. Collisions are axis-aligned box checks.
- **Speed:** normal scroll speed is 4 px per frame, doubled by ↑ and halved by ↓. Everything that scrolls uses the same speed, and a closed gate sets it to 0.
- **Fuel:** a full tank is 50,000 units, burning at the current speed each frame (about 7 minutes at normal speed). Flying over a tank adds 30 units per frame.
- **Spawning:** enemies, tanks and scenery spawn at random distances based on how far you have traveled.
- **Audio:** 8-bit WAV files are decoded with the Web Audio API. One-shot sounds (bullet, explosion) and loops (engine, refuel, low fuel) are handled separately.
- **Saving:** the whole game state is serialized to JSON. Sprites are stored by name and re-attached when loading.

## Saved data

The game uses the browser's `localStorage`, so data stays on your device and browser:

| Key | Contents |
|---|---|
| `rr_save` | The full game state for **Continue** |
| `rr_hi` | Best score |
| `rr_imm` | Immortal mode on / off |

Clear your site data to reset everything.

## Project structure

```
.
├── river_raid.html   # the whole game: HTML, CSS, JavaScript, sprites, sounds
└── README.md
```

## Publishing on GitHub Pages

1. Rename `river_raid.html` to `index.html` (or keep the name and open `/river_raid.html` in the URL).
2. In your repository go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select your main branch and the `/ (root)` folder, then save.
4. After a minute the game is live at `https://<your-username>.github.io/<repository-name>/`.

## Known limitations

- **Keyboard only:** there are no touch controls, so it is not playable on a phone yet.
- **Audio:** the embedded sounds are 8-bit (mu-law) WAV files. Current browsers decode them, but a very old browser may stay silent.
- **Saves are per browser:** progress does not move between devices.
- **Not included from the original project:** the reinforcement-learning agent, the training code and the Covid Raid spin-off.

## Built with

This project was built with **Claude Sonnet 5.5** (by Anthropic).

## Credits

- **Author:** Mohammad Kadkhodaei
- **Original game:** *River Raid* by **Carol Shaw** (Activision, 1982). This project is a fan tribute.
- **Idea and base code:** inspired by and ported from [masoudhassani/river_raid](https://github.com/masoudhassani/river_raid), a Python recreation of River Raid built for reinforcement learning. The game rules, collision sizes, sprites and sound files come from that project.
- **AI assistant:** [Claude Sonnet 5.5](https://www.anthropic.com) by Anthropic.

*River Raid is a trademark of its respective owners. This is an unofficial fan project and is not affiliated with Activision.*
