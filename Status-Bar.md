# Status Bar (Sketchybar)

This page provides a detailed guide to the Sketchybar configuration, which is a highly customized, Lua-based setup for **[SbarLua](https://github.com/FelixKratz/SbarLua)**. It explains the loading process, file structure, and how to make your own customizations.

## Configuration Flow ⚙️

The entire status bar is loaded from the `sketchybarrc` file, which orchestrates a series of Lua modules in a specific order. Understanding this flow is key to modifying the bar.

1.  **`sketchybarrc` (Entry Point)**
    This script is the first file executed. Its job is to load the necessary helper scripts and then kick off the main configuration process by loading the `init` module.

2.  **`helpers/init.lua` (Dependencies)**
    Before the bar is configured, this script runs to set up any helper binaries or dependencies. This includes compiling C-based event providers that supply real-time data for things like CPU and network load.

3.  **`init.lua` (Core Configuration)**
    This is the heart of the setup. It efficiently loads the entire configuration between `sbar.begin_config()` and `sbar.end_config()`. It loads modules in this sequence:
    * **`bar.lua`**: Sets the bar's global properties (height, color, position, etc.).
    * **`appearance.lua`**: Defines the visual style, including the Catppuccin color palette, fonts, and default styles for icons and labels.
    * **`items/init.lua`**: Loads all the individual items that will appear on the bar.

4.  **`items/init.lua` (Item Manifest)**
    This file acts as a manifest, loading all the bar items (spaces, widgets, menus) in the desired order, from left to right.

5.  **`sbar.event_loop()` (Activation)**
    After all configuration is loaded, `init.lua` calls this function. This starts the Sketchybar event loop, making the bar active and allowing it to respond to real-time system events.

---
## File Structure 📂

The configuration is broken down into a modular structure. Here is a summary of the most important files and their purpose.

| File / Directory | Purpose |
| :--- | :--- |
| **`sketchybarrc`** | The main entry point for the configuration. |
| **`init.lua`** | The core configuration file that loads all other modules. |
| **`appearance.lua`** | Defines the color palette (Catppuccin), themes, fonts, and default styles. |
| **`bar.lua`** | Configures the main bar's global properties (height, padding, blur, etc.). |
| **`settings.lua`** | Contains global settings that are reused across multiple files. |
| **`icons.lua`** | A centralized file defining all icons (SF Symbols, Nerd Fonts) for consistency. |
| **`helpers/`** | Contains helper scripts and compiled binaries for providing real-time data. |
| `helpers/event_providers/` | C binaries that efficiently supply data for widgets like CPU and network load. |
| **`items/`** | Contains the configuration for all individual items displayed on the bar. |
| `items/init.lua` | The manifest that loads and positions all items (`spaces`, `calendar`, `widgets`, etc.).|
| `items/widgets/` | Contains the configuration for interactive widgets like volume, battery, and Wi-Fi. |
| **`plugins/`** | Contains Lua scripts that provide complex logic for bar items, such as the Spotify widget. |

---
## Customization Guide 🎨

To customize the bar, edit the corresponding files in the configuration. Here are the most common adjustments:

* **To change colors or the active theme**:
    Modify the `M.colors.active` variable in **`appearance.lua`**. You can also define entirely new color palettes here.

* **To adjust fonts**:
    Add or change font definitions in **`fonts.lua`**.

* **To swap icons**:
    Edit the icon definitions in **`icons.lua`**. This file is set up to easily switch between SF Symbols and NerdFont icons.

* **To change global settings** (like bar height or padding):
    Modify the values in **`settings.lua`**.

* **To add, remove, or reorder items**:
    Edit the files in the **`items/`** directory. To change the order or remove an item, you must update the `require` statements in **`items/init.lua`**.

* **To modify complex widget behavior**:
    For items that require advanced logic (like the Spotify integration), edit the corresponding Lua script in the **`plugins/`** directory.