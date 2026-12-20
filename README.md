# Unlock 60 FPS - MHP3rd (PPSSPP)

A CWCheat mod for Monster Hunter Portable 3rd (PSP `ULJM05800` and HD Ver. `NPJB40001`) that unlocks a true 60 FPS, with compensation for the systems that used to run at double speed.

Based on LunaMoo's original "Unlock 60 fps" cheat (2015). Full credit for the foundation goes to LunaMoo. The compensation work on top is by blue.

Made by blue with the help of Muse Spark (AI).

## What it does

- The game renders a real, unique frame 60 times per second. This is not frame interpolation.
- The game was built around a fixed 30 FPS step with no central clock, so compensation is done per system: animation speed, monster behavior, hunter stamina, camera, environment (water, cloth, flags), weapon charge and timing windows, cooking timer, menus and HUD animation, and more were checked against the game files and slowed back to their original pace.
- Cutscene movies still play at their native 30 FPS so audio stays in sync.
- Particle effects (smoke, fire, sparks) run at double speed. Compensating them was attempted, but it caused a crash, so it was removed rather than shipped broken.

## Install

1. Download the `.ini` for your version (PSP or HD Ver.).
2. Copy it into PPSSPP's Cheats folder, replacing the old file if there is one. Keep the exact filename (`ULJM05800.ini` or `NPJB40001.ini`) - do not rename it.
3. Enable "Unlock 60 fps" in PPSSPP's cheat menu.
4. Start the game fresh. Do not load an old savestate.

"Restore 30fps" exists only to return to the original 30 FPS: turn Unlock off first, then enable Restore. Never enable both at the same time - they fight each other every frame and can crash the game.

## Requirement: stable 60 FPS

Because the game advances one fixed step per frame, game speed follows the frame rate your device actually achieves. At 45 FPS the game itself runs at three-quarter speed.

- Average of at least 57 FPS: safe.
- Occasional dips to 55 FPS: fine.
- Often below 55 FPS: lower graphics settings or rendering resolution, or stay at 30 FPS. An unstable 60 feels worse than a stable 30.

## Honest state and bug reports

This release is not fully stable in every situation yet, and testing was limited. Other cheat mods with their own per-frame timers may run fast alongside this one until they are updated for 60 FPS.

Bug reports really help. Please include your weapon or what you were doing, which other cheats were active, and a screenshot if the game crashed.

## Credits

- LunaMoo, for the original "Unlock 60 fps" cheat this is built on.
- Made by blue with the help of Muse Spark (AI).

## License

Licensed under the GNU General Public License v3.0 (see `LICENSE`).
