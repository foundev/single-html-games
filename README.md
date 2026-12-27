# single-html-games
Just fun proof of concepts in a single html file. Do not expect anything advanced graphically . Lots of three.js

Open `index.html` in a browser and click a game. There is nothing to install or build, and it all works offline. Progress saves in the browser.

| Game | File | What it is |
| --- | --- | --- |
| Pennant Fever '89 | `baseball.html` | NES-style baseball team manager: seasons, rookie drafts, trades, training, pitch-by-pitch games |
| Rum Row 1926 | `gangster.html` | Turn-based gangster simulator on a 3D city map |
| Embers of Thornwick | `rpg.html` | Isometric action RPG with a party: animated combat with pause, d20 rules, magic loot, and a new random world every game |
| Farline | `space.html` | Single-player space sandbox: mining, trade, missions, combat, industry |

Each game is one self-contained file. The three.js games carry a copy of three.js r160 (MIT) in their first `<script>` block; the game code is the second block.

In Embers of Thornwick only the village and the final throne room are fixed. The wood, the side dungeon, both barrow floors and the endless floors below the throne are generated from a world seed, along with their monsters, elites and chests. The seed is shown in the journal, and typing it in at the start of a new game gives the same maps.

Embers of Thornwick also carries its models and animations inside the file, all CC0: characters, skeletons and dungeon pieces by [Kay Lousberg (KayKit)](https://kaylousberg.com), and the village, trees, wolf and props by [Quaternius](https://quaternius.com).

All four games have music and sound effects, synthesised in the browser with Web Audio, so there are no audio files. Music and sound can be switched off separately in each game.

To add a game, drop in a new `.html` file and add a card to `index.html`.
