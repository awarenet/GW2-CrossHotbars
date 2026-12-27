# GW2 CrossHotbar

Controller support for Guild Wars 2 with configurable hotbars, live skill icons and cooldowns, and radial menus for mounts and other shortcuts.

[Download the DLL](../../releases) · [Configuration guide](CONFIGURATION.md)

## Install

**Memory Access (legacy Tier 2).** CrossHotbar reads Guild Wars 2 client memory to display your equipped skills and cooldowns and support controller navigation of native menus. Optional HUD settings can also move or hide native UI elements. [Raidcore Addon Policy](https://raidcore.gg/gw2/addon-policy)

You’ll need a working Nexus installation. The Nexus setup guide covers Windows, Linux and Steam Deck. [Nexus installation guide](https://raidcore.gg/gw2/guides/tools/nexus/installation)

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

If the controller sends the wrong actions, export your bindings from **Guild Wars 2 → Options → Control Options**, then import that file under **Nexus → Keybinds → Guild Wars 2**. The [configuration guide](CONFIGURATION.md) covers controller setup, remapping, Quick Use wheels and HUD layout.

### Optional addons

Nexus alone is enough for controller bindings, hotbars, skill icons and cooldowns.

- **RealTime API (RTAPI)** lets CrossHotbar detect the character selection screen and enable controller cursor controls there. It also reports whether Action Camera is active, so CrossHotbar can tell when to toggle it as you enter or leave Cursor Mode. For personal skill-cast diagnostics, turn on **Debug → Enable RTAPI observations** in CrossHotbar options. [RealTime API](https://raidcore.gg/gw2/addons/rtapi)
- **Unofficial Extras (requires ArcDPS)** can pass live Guild Wars 2 keybind updates to Nexus. CrossHotbar uses those bindings to send actions from your controller. You can also import your Guild Wars 2 bindings into Nexus manually using the steps above. [Unofficial Extras](https://raidcore.gg/gw2/addons/168)

## Update or uninstall

Close Guild Wars 2 before replacing or removing `addons/gw2_crosshotbar.dll`. To update, replace it with the new DLL. To uninstall, remove it. Keep `addons/gw2-crosshotbar/settings-v2.json` if you want to reuse your settings later.
