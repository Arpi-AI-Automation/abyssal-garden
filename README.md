# Abyssal Garden

**A dreamy underwater world you can swim through, right in your browser — with sharks to dodge, turtles to find, and math to practise.**

Towering kelp forests, sunbeams pouring through a rippling surface, a sunken ship, manta rays gliding overhead.
And all of it is made by code: no images, no 3D models, no sound files. The whole world fits in **one 151 KB HTML file**.

![Kelp forest with a stone whale tail and a manta ray](.github/screenshots/whale-fluke.jpg)

## Try it

1. Download [`index.html`](index.html).
2. Open it in **Chrome** or **Edge** on a desktop computer.
3. Wait a few seconds while the world is built, then press **Dive in**.

Nothing to install, and it works offline. It needs a browser with **WebGPU**. If you see *"This scene needs WebGPU"*, update your browser or switch to Chrome / Edge.

## How a run works

Before you dive, the menu asks how you want to play. Four buttons fill the choices, or you can change them yourself. The last choices and your name are remembered in this browser.

| | Sharks | Hearts | Sea monsters |
|---|---|---|---|
| **Easy** | 5 | 5 | 1, at 3:00 |
| **Normal** | 4 | 3 | 1, at 2:00 |
| **Hard** | 12 | 2 | 4, first at 1:00, then every minute |
| **Crazy** | 50 | 1 | 10, first at 1:00, then every minute |

Sharks can be **1 to 50**. That number is the total for the dive. One or two are there at the start, and the rest arrive over the first **45 seconds**, out in the water rather than on top of you. Hearts can start at **1 to 9**. You can hold 5, or more if you started with more than 5. Sea monsters can be **off, or 1 to 10** appearances. **Rare** is every 3 minutes from 3:00, **Normal** every 2 minutes from 2:00, **Often** every minute from 1:00. Each one still takes a heart and then leaves.

Sharks get a little faster as the minutes pass, and they stay in the area. An arrow at the edge of the screen points at the nearest ones you cannot see.

- A shark that spots you circles and speeds up for a couple of seconds before it can catch you. The red edge glow and the heartbeat start then.
- **Sprint** (`Shift`, or a second finger) is faster than a chase, but only for a short burst. The gold bar is stamina.
- Thick kelp and the inside of the sunken ship break its line of sight. Getting far enough away does too. It then gives up and goes back to wandering.
- Once that warning is finished, the shark's head reaching you costs one heart, even if you have looked away. A flicker of kelp does not cancel a bite that was already coming. The hold of the ship still keeps you safe.

On Normal you start with **three hearts**, and you can hold up to **five** (more, if you chose a higher start). Empty hearts on the HUD are the room you have left. The line under the clock shows the setup for this dive. You have **75 seconds of air**. The cyan bar is air. Swim up to the surface to fill it. When it is low you hear a warning beep. Running out of air, or being caught, costs a heart. The screen blinks for 2 seconds and the shark is pushed away, so one bite is one heart. The last heart ends the run.

**Gold coins** sit in the kelp, around the wreck and near the seabed. They glow. **Golden fish** swim about and dart away if you get close; they are worth more, and a right answer also gives a heart. A compass ring at the bottom left points toward the nearest coin.

Two turtles patrol slowly. The **green** one gives a heart (it will not go past five). The **black** one, with red eyes, takes a heart. Either one swims off and comes back somewhere else after 12 seconds.

On Normal, at **two minutes**, a huge sea monster rises in front of you, the water goes dark, and the view shakes. It takes one heart and then sinks away. Other setups can turn that off, or bring it back on a timer.

Touching a coin or a golden fish freezes the whole garden, including the sharks and the air, and asks a math question. You have 20 seconds. The questions stay at the same level the whole time: times tables up to 12×12, adding two two-digit numbers, or subtracting two two-digit numbers without going below zero. A right answer scores points, and a streak of right answers is worth more each time. A wrong answer or a timeout costs a heart, and the right answer is shown for a moment so you can see it. Type the number, or tap the pad. Only digits are accepted.

The clock is at the top. Type your name on the setup screen (letters are fine there; the math box still takes digits only). It is remembered (`abyssalName`). **Game over** shows the score, the setup, how many coins and fish you found, and the time. You can fix your name there. **Rankings** (on the menu and on game over) keeps each finished dive: name, score, time, the local date, and the difficulty. It shows the top 10 scores and the top 10 times, and you can filter All, Easy, Normal, Hard, Crazy, or Custom, so an easy score does not sit on top of a crazy one. The swim you just finished is highlighted. Best scores for the setup you have selected are stored apart from the others (`abyssalBests`, `abyssalRanks`).

The rules live in [`source/src/game.js`](source/src/game.js).

## What's down there

- **Kelp forests** that sway in the current and sparkle with tiny gold and green specks
- **Light rays** streaming down from a wavy surface, with shimmering caustics on the sea floor
- **A sunken wooden ship**, a **giant stone whale tail**, rock arches, canyons and floating boulders
- **Manta rays**, schools of fish, rising bubbles and drifting particles
- **A purple grotto** with glowing magenta ground cover, coral and barrel sponges
- **A soundscape** made up as you listen: a deep rumble, distant whale calls, soft chimes and bubbles

| | |
|---|---|
| ![Shipwreck](.github/screenshots/shipwreck.jpg) | ![Looking up through the kelp](.github/screenshots/kelp-forest.jpg) |
| ![Barrel sponges](.github/screenshots/sponge-garden.jpg) | ![Light rays over the kelp basin](.github/screenshots/light-rays.jpg) |

![The purple grotto](.github/screenshots/purple-grotto.jpg)

## Controls

| | Keyboard & mouse |
|---|---|
| Look around | Move the mouse |
| Swim | `W` `A` `S` `D` |
| Up / down | `E` / `Q` |
| Sprint (uses stamina) | Hold `Shift` |
| Refill air | Swim up to the surface |
| Jump to a viewpoint | `1` to `6` (the spots in the screenshots) |
| Menu | `Esc` releases the mouse and opens the menu with the list of controls; **Resume** takes you back |
| Sound on / off | `M` (sound starts when you dive in) |
| Performance stats | `H` |
| Detail level | **Low**, **Medium** or **High** in the menu (reloads the page) |

The seabed, cliffs and arches are solid: you glide along the rock instead of swimming into it, and you still fit through every tunnel and arch. Kelp, plants, corals, sponges, loose rocks, the floating boulders, the ship and the whale tail you can swim through.

**On a touchscreen:** hold one finger down to swim forward and slide it to steer. Put a second finger down to go faster. The `≡` button in the corner opens the menu. Phones always show the scene in landscape and start on Low or Medium detail. (Touch support is experimental.)

## Detail levels

The **Low**, **Medium** and **High** buttons in the menu pick the detail level; the current one is lit. Each level is the same world, built with less in it:

| Level | What it is | Picked on a first visit for |
|---|---|---|
| **High** | The full scene | Computers |
| **Medium** | Half of the leaves, sparkles and pebbles; small rocks, sponges and corals cast no shadows | Phones with 8 GB of memory |
| **Low** | A quarter of the leaves, no anti-aliasing, coarser rocks and corals, simpler lighting, 480p to start with | Other phones, and computers with 4 GB of memory or less |

If loading crashes the tab, or the graphics driver gives up, the page starts again one level lower. Your browser remembers the level, and the resolution and draw distance the scene settled on, for the next visit.

## How it works

- The seabed is sculpted on your graphics card every time the page opens, then decorated with about two million kelp leaves and plants, tens of thousands of rocks, and thousands of sponges, corals and fish.
- Everything is drawn with **WebGPU** directly. No game engine or 3D library is used.
- The ship, whale tail, mantas, fish and corals are built from simple mathematical shapes.
- The sound is synthesized live with the Web Audio API.
- It's built to run smoothly: about 180 fps at 2560×1440 on an RTX 5070 Ti. On slower hardware it aims for 60 fps by lowering first the resolution and then how far away plants and rocks are drawn, in small steps. The scene is already running, blurred, behind the start menu, so most of that tuning is done before you dive in. A low-end phone (Samsung Galaxy A16) reaches about 20 fps at 670×372 on Low.

## Make it your own

The readable source code is in the [`source`](source) folder. To change something and rebuild `index.html` you need [Node.js](https://nodejs.org) 18 or newer:

```bash
cd source
npm install
npm run build
```

This writes a new `index.html` next to this README. `npm run build:readable` writes an unminified version instead, which is easier to debug in the browser's developer tools.

`npm run build:dev` writes a separate `dev.html` with two extra tools that are not part of `index.html`: `F` flies the camera along a one-minute path through the whole world, and `B` runs that flight as a benchmark and reports frame and GPU times.

| File | What's inside |
|---|---|
| [`source/src/world.js`](source/src/world.js) | The world layout: rock walls, arches, tunnels, kelp forests, sponge gardens, fish schools, mantas, the ship and the whale tail. **A good place to start.** |
| [`source/src/shaders.js`](source/src/shaders.js) | The look: water and fog colors, lighting, kelp, rocks, the water surface and light rays (WGSL shader code) |
| [`source/src/main.js`](source/src/main.js) | The renderer, the camera, the controls, the six viewpoints and the camera path the world is laid out around |
| [`source/src/game.js`](source/src/game.js) | Sharks, turtles, the sea monster, air, stamina, coins, golden fish, the math questions and the score |
| [`source/src/audio.js`](source/src/audio.js) | The soundscape, the heartbeat while a shark is hunting, and the stings for hearts and the monster |
| [`source/src/quality.js`](source/src/quality.js) | The detail levels: which one a device starts on, and what is remembered between visits |
| [`source/src/math.js`](source/src/math.js) | Noise, random numbers and mesh-building helpers |
| [`source/src/dev.js`](source/src/dev.js) | Development tools (fly-through and benchmark), only in `dev.html` |
| [`source/template.html`](source/template.html) | The page around the scene: loading bar, start menu, links and their styles |

Some easy first tweaks:

- **Water color:** `WCOL` (blue-green water) and `PCOL` (purple grotto) near the top of the shared scene code in `shaders.js`
- **Sunlight color:** `SUNC` right next to them
- **Brightness and light rays:** `EXPO` and `RAYS` in `main.js`
- **Swimming speed:** search for `26 : 7` in `main.js` (fast speed : normal speed)

## License

[MIT](LICENSE): free to use, change and share, including in your own projects.

The underwater world was made by Maksymilian Dendura ([Noniv/abyssal-garden](https://github.com/Noniv/abyssal-garden)). This project keeps that license and that credit.
