# Free Running (SLES-54559)

This patch completely separates the game from its disc image. It also disables a lot of the game's nasty post-processing effects, making it look a lot less blurry and misaligned. However, this game has a full pnach cheat in PCSX2's games database that needs to be applied or else you'll repeatedly fall through the floor. For this reason, you'll need to put the included PNACH cheat into your "cheats" directory and enable at least the Automatic Gamefixes cheat. The Widescreen and 50 FPS patches are optional but highly recommended.

You'll also need to set the game's automatic rendering fixes manually. Use these screenshots as a guide:

Credit goes to modeco80 for finding the the initial disc check, which was the only thing I couldn't find, as the game was previously fully loading through Host Filesystem, but needed a blank disc image to finish booting.