# The Guide

> [!WARNING]
> This guide was originally written by `kiresenoj` on the LE Discord, it is not official and was not tested in depth.
> Any bugs, issues, crashes, etc caused by the steps performed in this guide are at the fault of the user and not will not be addressed.


**Disclaimer**  
This has only been tested by myself and two co-op buddies. We’ve cleared most of the game with no issues on the latest couple DS3LE-Lite builds with minimal crashing. Seamless causes crashes, DS3LE causes crashes. Either way, we'd have hours of uninterrupted gameplay usually. Your mileage may vary. Anyone is welcome to adapt, steal, rebuild, etc. It's bad coding anyways. I'll attach some screenshots of my install folders as well. 

---

_**Setup Steps**_

**1. Install mods normally and separately first**  
In your Game folder you should have:  
- `Modengine2` folder  
- `SeamlessCoop` folder  
- `lighting_engine` and `ds3le_atmosphere_presets`folders (from DS3 Lighting Engine)  
- `ds3sc_launcher.exe`  
- `dxgi.dll`,`nvngx_dlss.dll`, and `license.txt`
- Shaders placed into `Modengine\mod\`  

I'll attach a photo of my game folder to compare.

**2. Configure Seamless Coop as an external DLL in Modengine (if not already)**  
Open `config_darksouls3.toml` in your Modengine folder and edit the `external_dlls` line to path to your Seamless coop dll. Example from my install:   

external_dlls = ["C:\\Program Files (x86)\\Steam\\steamapps\\common\\DARK SOULS III\\Game\\SeamlessCoop\\ds3sc.dll"]

Your path could be different, so double check it for your install! I recommend Seamless coop first in your external dll list if you are using more together. 

**3. Move Lighting Engine’s dxgi.dll**  
Take the `dxgi.dll` that normally sits in your `Game\` folder and move it into `Game\lighting_engine\`. We're going to use it still, but keep it out of the way so it doesn't fight with seamless. 

**4. Duplicate nvngx_dlss.dll**  
Make an extra copy of  `nvngx_dlss.dll` so that it exists in both `Game\` **and** `Game\lighting_engine\`.

**5. Add the custom dxgi.dll**  
Copy my custom `dxgi.dll` into your `Game\` folder.  
- As long as you did things in  the right order, you should now have *two different* dxgi.dll files:  
  - `Game\dxgi.dll` → the custom shim  
  - `Game\lighting_engine\dxgi.dll` → the lighting mod’s DLL  

**6. Launch the game**  
Run `launchmod_darksouls3.bat` from Modengine.  
- Seamless Coop should appear on the main menu.  
- Press **F1** in-game to bring up Lighting Engine’s config menu.

**_Some troubleshooting notes:_**

- This configuration **does not** play well with the Proper PC Experience mod I've seen a lot of folks use. I built an even jankier version for my buddy with an ultrawide to get them all to play nice, but its not worth sharing. DS3LE does a lot of the same stuff anyways! 

- We had the most crashes when one of the people hosting sat at bonfires or when manipulating the main menu too fast. Idk, don't ask me. 

- If the game doesn't launch at all, you probably got your dxgi.dll's mixed up. If the game launches with seamless coop, but it seems like the lighting mod is off (too dark, no F1 menu), its probably a graphics config file in your User/(name)/Roaming/Dark Souls 3 folder.


## The Shim DLL

The DLL can be found [here](https://discord.com/channels/1107739159180873789/1414790044635365477/1414790161358655571).