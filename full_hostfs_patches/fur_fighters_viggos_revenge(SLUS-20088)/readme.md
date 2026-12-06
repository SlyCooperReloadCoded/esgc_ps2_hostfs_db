# Fur Fighters: Viggo's Revenge (SLUS-20088)

This xdelta patch fully separates the game from its disc image, solving its LBA-sensitivity and allowing modifications to its filesystem. Once the Host Filesystem setup has been prepared and the executable has been patched, you'll need to do a bit more setup. First, create a folder named "ps2image" and move the "disk0" folder, the "disk1" folder, the "disk2" folder, and the "LEGAL.RAW" file into this new folder. Finally, you'll need to copy the "IOP" folder into the new "ps2image" folder so it's both next to the executable and inside the new folder. Your finished setup should look like this:

<img width="1484" height="384" alt="1" src="https://github.com/user-attachments/assets/3b21163b-a2f0-4c0b-aa03-ff676df133b1" />

<img width="1407" height="380" alt="2" src="https://github.com/user-attachments/assets/471500a3-9423-44ee-9425-d627ad901de7" />

Credit goes to modeco80 for this patch.
