# Initial Setup
Legacy printers are supported out of the box , as they don't use the new HTTP API.<br>
However, not all legacy printers support automatic discovery. You may need to enter your printer's IP address manually.

For new printers (5M series+), you will need to enable LAN-Only mode to connect with FlashForgeUI

> Enabling LAN-only mode will *prevent* FlashCloud/PolarCloud from working, but provides the benefit of a true direct-connection to the printer. You will notice faster control and a smoother camera stream when comparing to Orca-FlashForge, or any of their cloud services.

The LAN-only mode setting is located in the same screen as the pairing code, see below

## Pairing Code
The Adventurer 5M, 5M Pro, and AD5X require a pairing code when connecting for the first time.<br>

You can find the code in this settings menu on the printer (Printer ID = pairing code)
<img width="816" height="447" alt="image" src="https://github.com/user-attachments/assets/63ceea70-c956-4626-9690-c4ce20d74018" />

Official FlashForge documentation on LAN-only mode can be found [here](https://wiki.flashforge.com/en/Orca-Flashforge-and-Flashmaker/orca-flashforge-quick-start-guide#connect-via-lan-only-mode)