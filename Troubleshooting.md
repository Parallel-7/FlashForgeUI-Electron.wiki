## Troubleshooting

### My printer is not being discovered automatically
- If your printer is before the 5M series, automatic discovery won't work. Use the direct IP connection option, and it will be saved for future usage.
- If your printer is 5M series+, first make sure LAN-only mode has been properly enabled. <br>
 After verifying, make sure your PC and printer are on the same network. 
- Occasionally the printer will not respond to the scan, so simply re-scanning can cause your printer to appear.

### The printer is found, but FlashForgeUI cannot connect
This applies to the 5M series, the AD5X and the Creator 5.
1. Turn on LAN-only mode on the printer.
2. Restart the printer. On some AD5X and older 5M firmware, the printer opens the connection only when it starts in LAN-only mode.
3. Check the pairing code. On the 5M series and the AD5X it has 8 characters and can contain letters. If the code changed on the printer, enter the new code.
4. Make sure your PC and the printer are on the same network.

### FlashForgeUI says the printer is not in LAN-only mode, or shows "Lan mode error"
The printer refused the request because it is in cloud mode. Turn on LAN-only mode on the printer, then connect again.

### Can I use FlashForgeUI and the FlashForge cloud at the same time?
It depends on the printer and its firmware:
- **Adventurer 5M / 5M Pro, firmware 5.1.8 and later:** yes. FlashForgeUI works in cloud mode and in LAN-only mode.
- **AD5X, firmware 3.1.5 and later:** only until the next restart. If you switch to cloud mode while FlashForgeUI is connected, it keeps working. After a restart in cloud mode, FlashForgeUI cannot connect.
- **All other firmware, and all Creator 5 / 5 Pro firmware:** no. Use LAN-only mode.

On a 5M or 5M Pro, update to firmware 5.1.8 or later if you want to use both at the same time.

### ETA or filament usage is missing or incorrect
This can appear in a few ways, most common are the ETA showing the current time , or filament usage in grams being 0
- The file has been sliced with OrcaSlicer and lacks the correct (and correct ordering of) metadata.<br>
FlashForge printers only "broadcast" this information to the API for files sliced by Orca-FlashForge.<br>
Both slicers include the information, but in different formats, and FlashForge printers only look for/accept the format from Orca-FlashForge.
- Please download and set up [this](https://github.com/GhostTypes/orca2flashforge) post-process script
- If you already have a script for MD5 generation, remove it and add `-m` to the end of this. It will generate both the MD5 hash and the corrected metadata.