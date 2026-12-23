# The quick menu

F1, a controller's Guide button, or Select and Start together open and close it. The game waits while it is open. A row of
commands is on top (Resume, Quick save, Quick load, Quit game), then the settings on their tabs, with a description of the
selected one and the keys that work. It opens where it was last closed.

| | Keyboard | Controller |
|---|---|---|
| Move, change a value | Arrows (or W A S D) | D-pad, left stick |
| OK: the next value, a command, a page | Enter, Space | Cross |
| Another tab | Q, E | L1, R1 |
| Put the default back | Del | Square |
| Back, and close from the top | Backspace | Circle |
| Close | F1, Esc | Guide, Select + Start |

The mouse works too: the pointer selects, the left button is OK, the right one is Back, the wheel moves.

A change takes effect at once, or at the game's next start where the description says so, and is written to `keys.ini`
(through a file beside it that then takes its place). F2 (Scaling filter), F11 and Alt+Enter (Window mode) change the same
values. What a key did is shown over the picture for two seconds, a failure for five.

## Where the settings come from

`host/quickmenu_table.inc` has every setting: its tab, name, line in `keys.ini`, default, choices and description. The names,
the words and the values are the launcher's; a game's own test can read this file and compare them.

Motion blur, Free camera, Texture pack and Infinite health do something in some games only. A game says which it has, and in which words, in
`menu.txt` in its game folder (the folder given with `--game-dir`):

```
# key in keys.ini | name | value = words | value = words
motion_blur | Motion blur | on = On (blended, as on a TV) | off = Off (sharp motion)
```

- What the file does not name is left out of the menu. Without the file the menu shows all of them.
- The first choice is not the default: that stays the runtime's own (`quickmenu_table.inc`).
- Voices appears when the game has a `voices.txt` (`second-disc.md`).
- A line that is not understood is left out and named in the log.

Ultrawide is among the aspect ratios only when the game's patch allows it, and the HDR settings only on Windows.

## Cheats

Gameplay's last row but one opens the **Cheats** page: Infinite health, a setting like the others (`infinite_health` in
`keys.ini`, off by default, `--infinite-health` for one run), then a row for each thing the game unlocks for a secret button
code. A game says where its own are in `cheats.txt` in its game folder; without the file there is no page. Numbers are
hexadecimal, `#` starts a comment:

```
# where each character's health is: the health now and its most, 32-bit words
infinite_health | 0064E14C 0064E150 | 0064E35C 0064E360
# where the game takes its codes: what to tell the player elsewhere, then what holds there (address and value; :1 a byte)
screen | Only while the title screen says Press Start. | 0064D164 0 | 0064D288:1 1
# name | buttons, one after another | what holds once the game took the code | what the row says
unlock | Black Zero | l1 l1 r1 r1 l1 l1 l1 l1 | 0064C956:1 1 | Zero's black armor, for the next game you start.
```

- **Infinite health** sets a health that is below its most back to it, once a frame, before the game's next one. It never
  touches a health of 0, so what ends a life at once still does, and it does not hold the game's own program: nothing is
  translated differently. The setting is offered only when the file has the line.
- **An unlock** closes the menu and presses the code's buttons for the player (3 frames down, 3 up; the player's own do not
  reach the game meanwhile). Then the program looks whether the game took it: "Black Zero: unlocked", or what went wrong.
  Outside the `screen` the rows are dimmed, with its words as the reason.
- What a game unlocks may end up in its save. Before the first one the memory card is copied to
  `<card>.backups/<card>.before-unlocks.ps2`, which is made once and never replaced; if that fails, no code is entered.

## Checking it

`ninja ps2menutest` builds a test that needs no game: moving, changing, asking twice, the pages, the cheats, `menu.txt`, the mouse, that
every choice is a value `keys.ini` knows, that the font has every character, and that the panel fits from 960 x 720 to
3840 x 2160. `ps2menutest <folder>` also writes pictures of the panel there. `ps2cheatstest` reads
`cheats.txt` and plays a made-up game: the refill, the presses, a code taken, refused and interrupted, the card's copy.
`ps2padtest` opens and closes the menu with a
controller.
