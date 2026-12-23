# Voices from a second disc

A game that came out with other voices in another country can take them from the player's own copy of that disc. The text and the
pictures stay those of the disc the game is built from. The program ships no sound: a script of the game's makes one file from the two
discs on the player's PC.

## For the player

**Voices** in the quick menu (F1) shows the language the characters speak. A change is used when the game next starts, and is kept in
keys.ini (`voices = japanese`). `--voices <language>` wins over it for one run. Without the second disc's file the game keeps its own
voices, and the menu says that the disc is missing.

The line is shown only in a game whose folder names two languages.

## For a game

Two files in the game folder (`--game-dir`):

- `voices.txt`, always there: `voices English | Japanese`, the game's own language first. Lines that start with `#` are left out.
- `voices.bin`, once the player has added the second disc.

`voices.bin` is laid over the disc image (`runtime/src/second_disc.cpp`): the game reads its disc as before and finds other sectors in
some places. Nothing in the translated game changes. What to change is for the game's own script to know, as it depends on the game's
files. What works in general:

- **A file that has grown** goes beyond the image's end, and its record in the disc's folder says where it is now.
- **A file inside a pack of the game's** also goes beyond the end, and the pack's own table points there.
- **A film** keeps its place and its pictures. The other disc's sound goes into the same packets.

## The file

All numbers are little-endian. A sector has 2048 bytes.

| At | Size | What |
| --- | --- | --- |
| 0 | 16 | `ps2-second-disc` and a line feed |
| 16 | 4 | version: 1 |
| 20 | 4 | sectors of the image it was made for |
| 24 | 4 | sectors of the disc the game then sees |
| 28 | 4 | number of extents |
| 32 | 8 | fingerprint: 64-bit FNV-1a of the image's own sectors in the extents marked *known*, in order |
| 40 | 4 | sector of this file where the data starts |
| 44 | 4 | 0 |
| 48 | 12 each | the extents, in the order of the disc: first sector, number of sectors, flags |

The extents' data follows, one after another, in the same order. Flags: 1 *in use*, laid over the image only while the second disc's
voices are chosen; 2 *known*, part of the fingerprint. An extent without flag 1 must lie beyond the image's end.

What lies beyond the end can be read whichever language is chosen. A quick save holds the game as it was, with the places of the files
it knew, so it loads whichever language is chosen and goes on with the voices it was made with. The memory card's saves have no
language. Without `voices.bin` a quick save made with the second disc's voices still loads, but its voices are silent.

The file is left out, with a line in the log that says why, when the image has another size or fingerprint, when its table does not make
sense, or when it is not complete.

## Tests

`ninja ps2seconddisctest && ./ps2seconddisctest` makes a small image and its file and compares every sector and 40,000 reads of any
place and length with a plain copy in memory, chosen and not, and tries 14 files that must be left out.
