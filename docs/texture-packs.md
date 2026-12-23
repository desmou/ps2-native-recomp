# Texture packs

The runtime draws the pictures of a texture pack made for PCSX2 in place of a game's textures. Nothing is converted: the
files keep the names PCSX2 gave them.

## Using one

1. Make a folder named `textures` beside `keys.ini`: the folder of the quick saves (`--quick-dir`, else the memory card's).
2. Put the pack in it, as it is. Folders inside it are searched too (`SLUS-20960/replacements/...`), except those named
   `dumps`.
3. Start the game. The folder is read when the game starts.

**Texture pack** in the quick menu (F1) turns it on and off while you play and writes `texture_pack = on` or `off` to
`keys.ini`. It is on by default, and without a folder nothing changes. `--no-texture-pack` keeps it off for one run.

The pictures are `.dds` (BC1, BC2, BC3, BC7, or 24- and 32-bit colours) or `.png` (8 bits a channel). Alpha is the
console's: 128 is opaque.

## Limits

- A picture is kept at up to 4 times the size of the game's texture. Larger ones are reduced when they are loaded.
- The pack gets up to 512 MB of graphics memory, or half of that, or a quarter, and so on down to 64 MB, when the graphics
  chip has not got it. When it is full, the pictures not drawn for longest leave.
- A picture is loaded when its texture is first drawn, on other threads. Until it is there, a few frames later, the
  game's own texture shows.
- Not replaced: textures the console drew itself or copied inside graphics memory, and textures the game gives smaller
  levels (mipmaps) of its own.
- Only the draw program (`gs.wgsl`) knows packs, not the processor's renderer (`PS2_GS=cpu`) or the card path
  (`PS2_GPU_HW=1`).

## The names

`<texels>-<palette>-<format>`, or `<texels>-<format>` for a texture without a palette. With a clamp or repeat region that
leaves only part of the texture, `-r<width>x<height>` stands before the format; an axis without a region counts as 0.
Older packs write the region as `-r<16 hex digits>`: the smallest and largest x and y, 16 bits each, from the low end
x0, x1, y0, y1 (x1 and y1 not included).

- **texels** and **palette** are XXH3-64 hashes with seed 0, in hex, often without leading zeros.
- **format** is eight hex digits: PSM in bits 0 to 5, TW in 6 to 9, TH in 10 to 13, TA0 from bit 15, AEM in bit 23 and TA1
  from bit 24. The TEXA fields count only for 16- and 24-bit colours. Bit 14 is ignored: some packs have it set.
- The palette's hash covers its 16 or 256 colours as the texture reads them, 32 bits each.
- The texels' hash covers one of two things:
  - The 256-byte blocks as they lie in graphics memory, row by row. This is for the formats that fill whole words (32-bit
    colour and depth, 8- and 4-bit indices), when the texture is at least one block large, has no region across and
    does not start further down.
  - The rows of texels otherwise: one byte per index, or 32 bits per colour. For colours with a region that starts inside a
    block, each row is taken as many *bytes* further as the region starts *texels* into the block. That is how the names
    are made, so it is done here too.

## How it works

`runtime/src/gs/gpu/texpack.cpp` knows the files: the hash, the names, the picture formats, the smaller levels, the
threads. `runtime/src/gs/gpu/pack.inc`, inside `gpu.cpp`, gives textures their names and pictures their room.

- Names are worked out from the processor's copy of graphics memory, once for each texture and palette that is drawn, and
  only for sizes and formats the pack has. In a scene of Mega Man X8 that took 2 ms for 1200 frames.
- A picture lies in the decoded-texture buffer with its smaller levels behind it, down to the game's own size. Each pixel
  reads the two levels nearest its size on the screen, or detail smaller than a pixel would flicker.
- Flat 2D pieces that show whole texels (status bars, menus) are laid anew over those texels, from edge to edge. The
  console reads one spot of the texture per pixel; the finer pixels between would otherwise reach into the neighbour on
  a sheet of icons. Only pieces whose corners lie on half pixels and half texels are treated so.
- A pack's picture is always filtered between its own texels, also where the game asks for no filter: that choice was
  about texels the size of the game's.

## Tests

- `ninja ps2texpacktest`: the hash, the names, every picture format, the smaller levels, the folder and the threads. No
  game and no graphics chip needed.
- `ninja ps2texpackdrawtest`, then `PS2_GS=gpu PS2_SCALE=4 ./ps2texpackdrawtest`: every pixel of 13 kinds of texture, the
  setting off and on, other resolutions. With the argument `room`: more pictures than there is room for.

For tests only, not settings:

| Variable | Does |
| --- | --- |
| `PS2_TEXTURES=<folder>` | Reads this folder instead of `textures` |
| `PS2_TEXTURES_WAIT=1` | Waits for every picture asked for at the end of each frame, so runs are repeatable |
| `PS2_TEXTURES_SHIFT=0` to `3` | Keeps pictures at up to 1, 2, 4 or 8 times the size |
| `PS2_TEXTURES_ROOM=<KB>` | Gives the pack this much graphics memory |
| `PS2_TEXTURES_LOG=<file>` | Writes the name of every texture looked up; the line starts with 1 when the pack has it |
