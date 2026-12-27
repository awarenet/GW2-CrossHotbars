# Configure GW2 CrossHotbar

[Install or update CrossHotbar](README.md#install) · [Required addons](README.md#required-addons)

Log in to a character, press **Ctrl+O**, and open **GW2 CrossHotbar** options in Nexus. Close the Nexus window after opening an editor so you can see the full editor. CrossHotbar pauses gameplay actions while you edit.

## Set up your controller

- Connect your gamepad. CrossHotbar detects SDL3-compatible controllers automatically. With Steam Input, choose the **Gamepad** template and remove overlapping keyboard and mouse outputs so each button sends one input.
- Set your keyboard bindings in **Guild Wars 2 → Options → Control Options**. ArcDPS with Unofficial Extras syncs them to Nexus automatically. Use **Edit bindings** in CrossHotbar to choose which game action each controller button triggers.
- To use the right stick for aiming, bind **Toggle Action Camera** in Guild Wars 2. Set **Camera sensitivity** and **Invert camera Y** under **Camera**. R3 defaults to **Cursor Mode**, which lets you move the pointer with the right stick.

## Change bindings and profiles

1. Open **Edit bindings → Crossbars** and select a **Profile**. **Add profile** starts from the default mappings. **Duplicate** copies the current mapping. Edit **Profile Name** to rename the selected profile, or use **Delete profile** to remove it when you have another profile.
2. Click a slot or press its controller combination. **Base** is the layer with neither trigger held. **LT** and **RT** are the left and right trigger layers (L2 and R2 on PlayStation). Start and Select have separate slots for each layer. The editor also offers shortcuts for supported extra buttons on your controller.
3. Search for an action and click it to assign it, or drag it onto the slot. Drag between slots to swap assignments. **Clear binding** empties the selected slot. For example, select **RT + A** and choose **Heal** to put healing on that shortcut in this profile.
4. Enable **PlayStation glyphs** if you prefer those button labels. Use **Show empty slots** to display placeholders for unassigned buttons and confirmed empty skill slots on the gameplay HUD.
5. Select **Save bindings** to apply the draft, or **Cancel** to discard it. Use the **Profile** picker in CrossHotbar options to switch profiles. Each profile stores its button assignments. HUD layout, appearance and wheel definitions are shared.

On the default profile, **RT + A / R2 + Cross** uses Weapon 1, **A / Cross** on Base jumps, **B / Circle** on Base dodges, and **LB / L1** swaps weapons. L3 toggles Auto Run. **RB / R1** opens the Menu wheel, and **Select / View / Share** on Base opens the Mounts wheel.

## Set up a Quick Use wheel

Quick use wheels can be setup to provide a radial menu of any action.
You can set as many up as you please and bind them to a button on the gamepad

1. Open **Edit bindings → Quick Use wheel**. Choose **Menu** or **Mounts** with **Select Wheel**, or select **Add wheel** and enter a **Wheel Name**.
2. Select a segment and choose an action. Use **Add segment** or **Remove segment** to change the wheel. Use **Quick Use wheel size** to resize all wheels.
3. Return to **Crossbars**, select a button slot, and choose the named wheel from the **Quick Use wheels** action group. Select **Save bindings**. Deleting a wheel clears the button slots that referenced it across all profiles.

Hold the assigned button to open the wheel. Aim with the right stick or cycle with D-pad left/right, then release the assigned button to activate the highlighted action once. Press **B / Circle** or an available bumper to cancel. Use a crossbar slot for actions you need to hold down.

## Adjust the HUD

### Visibility and appearance

- **Hotbars → Always show LT / Base / RT** is enabled by default. The Base bar stays in the middle and holding a trigger highlights its bar.
- With the three-bar option off, choose **Always visible**, **Fade inactive**, or **Trigger held only** under **Visibility**. **Show base bar without triggers** displays Base at rest. With that option off, the trigger bars occupy the HUD at rest unless you chose **Trigger held only**.
- **Show skill names** adds names to the bars. **Show skill cooldowns** is enabled by default and displays timers when live recharge data is available.
- Under **Position and appearance**, set **Icon shape**, **Icon size**, **Spacing**, **Opacity**, and the active and inactive bar colours. Set **Icon border** to `0 px` to remove outlines. If you set a fixed **Border color**, select **Use active / inactive** to make borders follow the bar colours again.

### Move bars and native widgets

1. Select **Edit layout** and close Nexus options. In the floating layout panel, choose a **Component** such as the LT bar, Base bar or Quick Use wheel.
2. Drag the highlighted area. Enable **Snap to screen centre** to snap near the alignment guides. **Reset selected** returns one component to automatic placement. **Reset all positions** restores automatic placement for every component.
3. Select **Save layout** to keep the changes or **Cancel** to discard them.

Native widget positioning is experimental and depends on the Guild Wars 2 client build. The endurance ring follows the native health globe until you move the ring separately. Reset the ring’s position to make it follow the globe again.

### Hide native controls or change menu hover

- To keep the health globe and endurance visible, set **Guild Wars 2 → Options → Dynamic HUD → Skill Bar** to **Always Show**. The default CrossHotbar preset hides weapon skills, heal, utility and elite skills, profession skills, weapon swap, the mount shortcut and the top-left mini menu. Clear their switches under **Native UI** to show them again.
- **Menus → Auto hover on focus** moves the pointer to the highlighted control in supported panels and conversations. Turn it off to hover only while holding **LB / L1**.

## Back up, transfer or reset settings

CrossHotbar saves settings automatically to `addons/gw2-crosshotbar/settings-v2.json` in your Guild Wars 2 folder.

- In **Import / export JSON**, use **Export JSON file** for a backup, or **Copy JSON** to copy the full configuration to the clipboard.
- To restore a backup or move it to another installation, use **Import JSON file** or **Paste JSON**, then confirm **Import settings**. Import replaces the full configuration, including profiles, wheels, layout and appearance.
- **Reset to defaults** restores the original settings after confirmation. Export first if you want to keep your current setup.

## Troubleshoot controller input

| If you see | Check |
| --- | --- |
| Buttons or sticks do nothing | Expand **Debug** and find **Controller input**. Check the connected controller, the **Held** line and the stick readouts. If you use Steam Input, check that it sends gamepad buttons and joystick axes. Release buttons and centre the sticks after closing options or reconnecting. |
| An action is marked **Missing GW2 binding** | Assign the action a key in Guild Wars 2 and check that ArcDPS and Unofficial Extras are loaded. **Debug** lists the affected shortcuts. Direct mount actions may need individual mount binds. |
| A button fires twice or sends the wrong action | Remove duplicate Steam keyboard or mouse outputs, check the active **Profile**, and verify that ArcDPS and Unofficial Extras are loaded. A **Saved Nexus key** label can differ from the live key. |
| The right stick moves the pointer when you expect camera movement | Check whether Cursor Mode or a supported game panel is active. Close the panel or use the configured **Cursor Mode** shortcut to return to gameplay. Check that RealTime API is loaded and **Toggle Action Camera** has a key assigned in Guild Wars 2. |
