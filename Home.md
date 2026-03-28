# Wiki for Co-op Galactic War
For now only contains a guide on installation and uninstallation.


## Installation:
There are three ways to install. The best way is to download the latest release, and then do the following:
1. Unzip the media.zip file to get a 'media' folder.
2. Copy all files and folders from 'media' to your PA Titans installation directory. So just drag and drop it like in the picture:
<img width="920" height="969" alt="image" src="https://github.com/user-attachments/assets/2c309b91-5558-4139-86d5-26b3e61b3c0c" />

3. Launch the game.

Alternatively, if you have cloned this repository you can either copy ui and server-script into your install to overwrite everything, or run the python script [generate_mod.py](generate_mod.py) to generate a folder called media, then follow the same instructions as if you had downloaded the latest release.

**WHEN PLAYING IT IS IMPERATIVE THAT THE HOST AND CLIENTS HAVE THE SAME CLIENT MODS ACTIVE IF THOSE CLIENT MODS AFFECT ANYTHING RELATED TO UNITS, LIKE THE MORE PEW PEW MOD, AND ESPECIALLY GALACTIC WAR OVERHAUL. OTHERWISE YOU <u>WILL</u> CRASH.**

Also note that this is all locally hosted, so the host NEEDS to either have a router with functioning UPnP and UPnP enabled in-game, or to port forward port 20545 (you might have luck with other ports being forwarded if you pass a custom launch argument via steam launch option to use a different port but in my experience that seemed way more buggy). Alternatively, if the host and all clients are on the same local area network, everything should work fine.

## Uninstallation:
1. In steam, go into the properties for Planetary Annihilation: Titans.
<img width="400" height="238" alt="image" src="https://github.com/user-attachments/assets/1c40c3ef-b773-4e64-93d1-f0ae6b207c74" />

2. Click verify integrity of game files.
<img width="829" height="586" alt="image" src="https://github.com/user-attachments/assets/2a31ed9a-87e2-48d1-ae67-e47d74a239a7" />

If this fails, delete the entire game and then reinstall it. This shouldn't be necessary (hopefully).
