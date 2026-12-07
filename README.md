# Steel Serpents

A stealth game's prologue, made with [mojulo](https://github.com/zombico/mojulo) from one recipe. Coral goes in alone,
300 km off the coast of Maine, to find out what the fortress is building under its sea pen.

**Play it:** https://zombico.github.io/steel-serpents-mojulo-game-demo/

The front page is the game: its title, its chapters, its options and its credits. Start plays the chapters in order,
each one leading into the next; Levels opens any chapter you have reached. No install, no server beyond serving the
files.

## The chapters

The game opens on the supply boat already tied up in the fortress's sea pen: a short cinematic and a word from
Chandler, then you take over. He talks you through the rest on the radio as you play.

| | Chapter | Page |
|---|---|---|
| 1 | The hangar dock | `play/hangar-dock.html` |
| 2 | The cliff yard | `play/cliff-yard.html` |
| 3 | The research wing | `play/research-wing.html` |
| 4 | Prototype bay 1 | `play/prototype-bay-1.html` |
| 5 | Prototype bay 2 | `play/prototype-bay-2.html` |
| 6 | The engineering lab | `play/engineering-lab.html` |
| 7 | The walker bay | `play/aftermath.html` |

Each chapter is one packed page: its script is gzipped and the browser unpacks it as it opens, so a chapter is a
fraction of its full size to download. The first load of each still takes a moment.

## Controls

Keyboard and mouse, or a gamepad.

- `W` `A` `S` `D` or the arrows: move. The mouse looks (click once to capture it). `Space`: dive.
- `C`: crouch; hold `C` to lie down. `E`: use what is in reach, take down a guard from behind, or drag a sleeping one.
- Hold the right mouse to aim, then left click to fire a dart. A dart puts a guard to sleep in a few seconds.
- Hold `G` for the weapon menu: choose "unarmed" and left click punches. A full jab, cross, hook puts a guard down.
- `Space` or `Enter`: the next line of dialogue. Hold `Space` or press `Esc`: skip a scene.
- The ☰ button (or the gamepad's start): pause, restart, the controls, sound.

**Spotted up close.** When a guard sees you from a few metres off, time slows for three seconds: SPOTTED, the screen
drained and cold, a mark over the guard who saw you. Put him down in that time (a dart, a takedown, your fists) and
nobody knows; let it run out and the alarm goes up and he radios it in.

Sound starts with the first key press or click. A desktop browser with a GPU plays it best.

## Credits

A game by **Fulgren**. Made with **mojulo studio 3.2.0**. Starring Coral, Chandler and Commander Krait.

The roll is read from the recipe (`credits` in `recipe/world.json`) and is also in `credits.json`; the game shows it
from its title's Credits, and again after the last chapter.

## How it is made

`recipe/world.json` is the whole game as words: each chapter's building or ship, its guards and their routes, its
tasks, its scenes and their shots, its sound and its score, and its credits. `recipe/cast.json` names the characters
and the words they were made from. mojulo compiles the recipe into the game:

```bash
cd control
node scripts/spikes/jericho/build.mjs --out <folder> --shell --levels-at play/
node scripts/pack-page.mjs <folder>/<chapter>.html --out <packed>.html
```

The first writes `index.html` (the game's shell), `assets/` (its music), `credits.json` and one page per chapter;
the chapters go in `play/`, each packed by the second.

## What is not done yet

- Several of the radio lines are still placeholders in brackets.
- Krait is played by the garrison's figure, and carries a carbine rather than a pistol.
- In the walker bay the submarine is the vehicle library's attack submarine with no bay doors: the walker drives onto
  its deck and is gone. There is no great door out to the sea.
- The chapter list is the shell's general one: it heads the list "Modes" and its panel says "Players".
