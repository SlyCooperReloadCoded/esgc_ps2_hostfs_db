# Treasure Planet (SCUS-97146)

This patch separates all game data from the disc image, but still requires it be present for booting the game. This somewhat speeds up loading times and allows for modifying the game data, as the disc is LBA-sensitive. The patch takes the form of a PCSX2 PNACH cheat file, as the required modifications can be done via memory edits. Prepare this game via the usual Host Filesystem setup method, but instead of patching the executable, put the PNACH into PCSX2's "cheats" directory and enable both cheats. Note that the game expects filepaths of various case, so you'll need to enable case-shifting on Linux or use Windows.

The first cheat enables Host Filesystem loading. The second cheat is optional, but it tricks the game into thinking it's being run on a devkit, allowing one debugging feature to work properly. Note that if you choose to use this patch, you'll need to enable PCSX2's "Enable Extended RAM" option.

A debug freecam is also present, so the included PNACH cheat file also has a cheat to enable it. When it's active, press L3 to activate it and R3 to deactivate it. You can press X while it's active to teleport the player to the camera.
