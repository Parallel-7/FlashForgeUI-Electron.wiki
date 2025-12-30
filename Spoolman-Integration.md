# Spoolman Integration

- FlashForgeUI supports integration with [Spoolman](https://github.com/Donkie/Spoolman), automatically deducting usage when prints complete<br>
- Simply set the desired spool before starting a print, and it will be remembered for the next time.<br>
- The active spool can be adjusted at any time, if you accidentally started a print with the wrong spool selected, you can change it during the print without issue

### AD5X Disclaimer
Unfortunately it is not yet possible to use the Spoolman integration with AD5X printers.<br>
You will see this error message in the Spoolman UI's - This is **expected behavior**

<img width="580" height="126" alt="image" src="https://github.com/user-attachments/assets/3e449b9f-e128-4a8c-87a2-07b5e6b1d985" />

I hope to bring support for the AD5X , but further research is needed to come up with a reliable way.<br>
The AD5X only reports filament usage *overall* , like the 5M series, not *per-spool*, so it's not possible to track from the printer's API.


## Docker Example
This documentation assumes you have Spoolman configured in Docker.<br>
FlashForgeUI supports connecting to *any local machine* , if your Spoolman instance is on a secondary machine.
<img width="1078" height="100" alt="image" src="https://github.com/user-attachments/assets/37a5ff54-2472-425c-90b5-e3085c89f28c" />

## Settings
To enable Spoolman integration, go to Settings -> Network and scroll down
- Check the box to enable the integration service
- Put in the URL for your spoolman instance (localhost if running on the same machine as FlashForgeUI)
<img width="900" height="736" alt="image" src="https://github.com/user-attachments/assets/f3233364-66bd-4dbe-8bb6-dbe0c1a4ecc7" />

## Verify Connection
#### Before closing the settings menu, be sure to verify connection to Spoolman. Press save to activate the integration.

<img width="242" height="100" alt="image" src="https://github.com/user-attachments/assets/bb47a1f1-a8d9-4703-8eab-f6989526853d" />

## Setting the Active Spool
You can set/update the active spool at any time, from the Desktop *or* WebUI.<br>

#### If the integration has just been activated, you'll need to set the spool for the first time
<img width="611" height="523" alt="image" src="https://github.com/user-attachments/assets/97c3f9d2-c313-4394-b260-216097b92154" />

#### Press the button to bring up a selection window with all spools stored in Spoolman<br>

<img width="700" height="484" alt="image" src="https://github.com/user-attachments/assets/203f952c-fa80-41ff-a04c-557c7781b201" />

#### The active spool is now set, press the settings cog to change it at any time<br>

<img width="668" height="542" alt="image" src="https://github.com/user-attachments/assets/14fb40c1-e236-42e5-9502-2a2d38f0e2e0" />

## Setting the Active Spool (WebUI)

#### First, make sure you've enabled the Spoolman component<br>

<img width="1139" height="881" alt="image" src="https://github.com/user-attachments/assets/2a7e5e60-4805-463c-88bb-27405b298e74" />

#### Then, follow the same steps you would to set it in the Desktop UI<br>
<img width="752" height="708" alt="image" src="https://github.com/user-attachments/assets/6820fd29-ead4-4112-9ad8-6ae28fbd4fc0" />

