# Steel Serpents: Hidden Jericho

A stealth game's prologue, made with [mojulo](https://github.com/zombico/mojulo) from one recipe. Coral goes in alone,
300 km off the coast of Maine, to find out what the fortress of Hidden Jericho is building under its sea pen.

Open `index.html` and play the chapters in order. Each chapter is one self-contained web page under `play/`: no
install, no server beyond serving the files. With GitHub Pages turned on for this repository (Settings, Pages, deploy
from the main branch), the game plays at the repository's Pages address.

## The chapters

| | Chapter | Page |
|---|---|---|
| 1 | The supply boat | `play/supply-boat.html` |
| 2 | The hangar dock | `play/hangar-dock.html` |
| 3 | The cliff yard | `play/cliff-yard.html` |
| 4 | The research wing | `play/research-wing.html` |
| 5 | Prototype bay 1 | `play/prototype-bay-1.html` |
| 6 | Prototype bay 2 | `play/prototype-bay-2.html` |
| 7 | The engineering lab | `play/engineering-lab.html` |
| 8 | The walker bay | `play/aftermath.html` |

Each page is packed: its script is gzipped and the browser unpacks it as it opens, so a chapter is a fraction of its
full size to download. The first load still takes a moment. A finished chapter shows its results; open the next one
from the front page.

## Controls

Keyboard and mouse, or a gamepad.

- `W` `A` `S` `D` or the arrows: move. The mouse looks.
- `C`: crouch. `E`: use what is in reach. Left click: fire the dart.
- `Space` or `Enter`: the next line of dialogue. Hold `Space` or press `Esc`: skip a scene.

Sound starts with the first key press or click. A desktop browser with a GPU plays it best.

## How it is made

`recipe/world.json` is the whole game as words: each chapter's building or ship, its guards and their routes, its
tasks, its scenes and their shots, its sound and its score. `recipe/cast.json` names the characters and the words they
were made from. mojulo compiles the recipe into the pages:

```bash
cd control
node scripts/spikes/jericho/build.mjs --out <folder>
node scripts/pack-page.mjs <folder>/<chapter>.html --out <packed>.html
```

## What is not done yet

- The chapters are separate pages: finishing one does not open the next.
- Several of the radio lines are still placeholders in brackets.
- Krait is played by the garrison's figure, and carries a carbine rather than a pistol.
- In the walker bay the submarine is the vehicle library's attack submarine with no bay doors: the walker drives onto
  its deck and is gone. There is no great door out to the sea.
