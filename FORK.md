# desmou/ps2-native-recomp

A fork of [exoteric33/ps2-native-recomp](https://github.com/exoteric33/ps2-native-recomp) that carries the changes made
while porting four games with it:

- [Mega Man X8 Recomp](https://github.com/desmou/MMX8Recomp)
- [Contra: Shattered Soldier Recomp](https://github.com/desmou/CSSRecomp)
- [Galerians: Ash Recomp](https://github.com/desmou/GARecomp)
- [Mega Man X7 Recomp](https://github.com/desmou/MMX7Recomp)

## Branches

- `main` follows upstream's `main` and is never changed here.
- `recomps` is upstream plus this fork's changes: one commit per feature or fix, in order, on top of an upstream
  commit. When upstream moves on, the series is replayed onto its newer `main`, so the fork keeps its work and gets the
  author's.
- Tags `desmou-<date>.<n>` mark the versions the games are built from. The date is that of the upstream commit the
  series sits on, and `<n>` counts this fork's versions on that same base: `desmou-2026.12.09.1` is upstream as of
  9 December 2026 plus this fork's changes, and a fix on that base would be `desmou-2026.12.09.2`. Each game keeps a
  copy of one tagged version in its own `src/ps2-native-recomp` and records which one; fixes are made here and taken
  into the games by a new tag, not edited in a game's copy.

Changes that serve every game (frame generation, widescreen 2D and status bars, HDR, button prompts, VSync, the FPS
counter and others) are meant to be offered upstream. What a game needs that no other does belongs in the game's
folder (hud.txt, buttons.txt, widescreen-data.txt, the toggles files), not in the runtime.

## License

MIT, as upstream (LICENSE). This fork's own additions are under the same license.
