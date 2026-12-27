# GW2 CrossHotbar [![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/C7K52D88SR)

Controller support for Guild Wars 2 with configurable hotbars, live skill icons and cooldowns, and radial menus for mounts and other shortcuts.

[Download the DLL](../../releases) · [Configuration guide](CONFIGURATION.md)

## State
This has been tested using proton on a PC with an xbox like controller.
Testing on a steam deck is on the roadmap.

## Install

**Memory Access (legacy Tier 2).** CrossHotbar reads Guild Wars 2 client memory to display your equipped skills and cooldowns and support controller navigation of native menus. Optional HUD settings can also move or hide native UI elements. [Raidcore Addon Policy](https://raidcore.gg/gw2/addon-policy)

You’ll need a working Nexus installation. The Nexus setup guide covers Windows, Linux and Steam Deck. [Nexus installation guide](https://raidcore.gg/gw2/guides/tools/nexus/installation)

### Required addons

Install and enable these before loading CrossHotbar.

- **RealTime API (RTAPI)** reports the character selection screen and Action Camera state to CrossHotbar. This lets the controller work on character selection and lets CrossHotbar switch between aiming and cursor control. Install it from the Nexus addon library. [RealTime API](https://raidcore.gg/gw2/addons/rtapi)
- **ArcDPS and Unofficial Extras** provide live Guild Wars 2 keybind updates to Nexus so CrossHotbar can send the correct key for each controller action. Install ArcDPS through Nexus and load Unofficial Extras as an ArcDPS extension. [ArcDPS installation](https://raidcore.gg/gw2/guides/tools/arcdps/installation) · [Unofficial Extras](https://raidcore.gg/gw2/addons/168)

### Install CrossHotbar

1. Download `gw2_crosshotbar.dll` from the **Assets** section of a [release](../../releases). GitHub’s **Source code** archives contain the public repository files at that release tag.
2. Close Guild Wars 2 and open its installation folder. Look for `Gw2-64.exe`. On Steam, right-click Guild Wars 2 in your library and choose **Manage → Browse local files**.
3. Copy `gw2_crosshotbar.dll` into the `addons` folder next to `Gw2-64.exe`. Create the folder if needed.

   ```text
   Guild Wars 2/
   ├── Gw2-64.exe
   └── addons/
       └── gw2_crosshotbar.dll
   ```

4. Launch Guild Wars 2. Press **Ctrl+O**, go to **Addons → Installed**, and select **Load** for **GW2 CrossHotbar** if it’s disabled. Connect your controller and log in to a character to check that the hotbar appears.

Set your keyboard bindings in **Guild Wars 2 → Options → Control Options**. With ArcDPS and Unofficial Extras loaded, Nexus receives those changes automatically. The [configuration guide](CONFIGURATION.md) covers controller setup, remapping, Quick Use wheels and HUD layout.

## Update or uninstall

Close Guild Wars 2 before replacing or removing `addons/gw2_crosshotbar.dll`. To update, replace it with the new DLL. To uninstall, remove it. Keep `addons/gw2-crosshotbar/settings-v2.json` if you want to reuse your settings later.
