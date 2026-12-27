![CmdS — Desktop apps and developer tools](./assets/cmds.png)

## Selected work

| Project | What it does |
| :--- | :--- |
| [**ImAI**](https://github.com/mISka-cmd/ImAI) | Helps coding agents build and port Dear ImGui menus. The [C++ demo](https://github.com/mISka-cmd/ImAI/tree/main/examples/silt) runs on Direct3D 11 and OpenGL. |
| [**MCSkin3D LE**](https://github.com/mISka-cmd/MCSkin3D) | My fork adds Lua plugins and live language switching to a 2D and 3D Minecraft skin editor. |
| [**Sleeve**](https://github.com/mISka-cmd/mp3-sleeve) | Edits MP3 tags and embeds album covers in batches on Windows while keeping the original audio intact. |
| [**RobloxPNGBack**](https://github.com/mISka-cmd/RobloxPNGBack) | Restores missing Roblox avatars and thumbnails on Windows when DNS lookups for image servers fail. |
| [**Liquid Glass**](https://github.com/mISka-cmd/Liquid-Glass-Discord-BetterDicord) | A BetterDiscord theme with [CSS controls](https://github.com/mISka-cmd/Liquid-Glass-Discord-BetterDicord/blob/5f39e332b7c49287266fbe8455cac02085017aca/styles.css) for blur, brightness and shadows. |

## Inside the code

- `C++` [Reversing a panel animation](https://github.com/mISka-cmd/ImAI/blob/d2f8fed597b385cec54e669459afc51d57495d13/imgui-craft/assets/reveal.hpp) · The panel keeps its progress when you close it halfway through opening.
- `C#` [Reloading Lua plugins](https://github.com/mISka-cmd/MCSkin3D/blob/349a5acb60a4593953787f279791dbd983782955/Lua/LuaPluginManager.cs#L27-L74) · The editor clears old menu entries before loading each `plugin.lua` file.
- `Python` [Replacing cover art](https://github.com/mISka-cmd/mp3-sleeve/blob/af27a6317fb93fd81065b578e1a40a10f96a3f54/app.py#L75-L133) · Sleeve converts the image to JPEG and stores a single front cover in the ID3 tag.
