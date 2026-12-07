# <img src="https://cdn.modrinth.com/data/cached_images/28ef5fb89fc49aac86e4a6e941c05dae38d99c4f.png" width="32" alt="Pixel puzzle piece icon"> Compatibility

Which versions Wayworn runs on, and where its limits are.

## Minecraft versions

| Minecraft | Wayworn file |
|---|---|
| 1.21.11 | `wayworn-<version>+1.21.11.jar` |
| 26.1, 26.1.1, 26.1.2 | `wayworn-<version>+26.1.jar` |
| 26.2 | `wayworn-<version>+26.2.jar` |
| 26.3 | `wayworn-<version>+26.3.jar` |

All four builds pass the same client game tests. Other versions are not supported.

## Mods

| Mod | Notes |
|---|---|
| [Fabric API](https://modrinth.com/mod/fabric-api) | Required |
| [Mod Menu](https://modrinth.com/mod/modmenu) | Optional, adds the settings screen to the mod list |
| [Iris](https://modrinth.com/mod/iris) and [Sodium](https://modrinth.com/mod/sodium) | Optional, for shaders |

Wayworn is client only. It works in singleplayer and on any server, and the server doesn't need it.

## Shader packs

With shaders, glowing marks are drawn so that packs treat them as emissive, like spider eyes. How strong the glow looks depends on the pack. If a pack shows the marks wrong, please open a [compatibility report](https://github.com/Cloakyi/wayworn/issues/new?template=compatibility_report.yml).

## Limitations

- Only your own steps are recorded, never those of other players.
- Marks need a block to stand on. Nothing is recorded while flying, swimming, riding or in spectator mode.
- Glowing marks don't light up the blocks around them.
- Marks are tied to the save folder name in singleplayer and to the address on servers. Rename a world folder or connect through another address and Wayworn starts a new set of marks.

<br>

| | |
|:---|---:|
| [‹ How it works](How-it-works) | [Troubleshooting ›](Troubleshooting) |
