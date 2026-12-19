# Free Running (SLES-54559)

This patch completely separates the game from its disc image. It also disables a lot of the game's nasty post-processing effects, making it look a lot less blurry and misaligned. However, this game has a full PNACH cheat in PCSX2's games database that needs to be applied or else you'll either be unable to boot the game, or you'll repeatedly fall through the floor. For this reason, you'll need to put the included PNACH cheat into your "cheats" directory and enable at least the Automatic Gamefixes cheat. The Widescreen and 50 FPS patches are optional but highly recommended.

You'll also need to set the game's automatic rendering fixes manually. Use these screenshots as a guide:

<img width="1773" height="995" alt="1" src="https://github.com/user-attachments/assets/cf0a5085-6f34-4c53-8816-eb30154508fb" />
<img width="1769" height="1002" alt="2" src="https://github.com/user-attachments/assets/29fec3f9-f519-4bd1-8d53-dd8137bba173" />
<img width="1777" height="1097" alt="3" src="https://github.com/user-attachments/assets/47d0af86-f3e7-4dcb-b5a0-bffdac4e9e54" />
<img width="1784" height="1001" alt="4" src="https://github.com/user-attachments/assets/65e10cdc-39a9-4d43-bac5-1598e75a62b3" />

Credit goes to modeco80 for finding the the initial disc check, which was the only thing I couldn't find, as the game was previously fully loading through Host Filesystem, but needed a blank disc image to finish booting.
