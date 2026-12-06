# Treasure Planet (SCES-51776 and SCES-51777)

This patch separates all game data from the disc image, but still requires it be present for booting the game. This somewhat speeds up loading times and allows for modifying the game data, as the disc is LBA-sensitive. The patch takes the form of a PCSX2 PNACH cheat file, as the required modifications can be done via memory edits. Prepare this game via the usual Host Filesystem setup method, but instead of patching the executable, put the PNACH into PCSX2's "cheats" directory and enable both cheats.

Note that the game expects filepaths of various case, so you'll need to enable case-folding on Linux or use Windows.
