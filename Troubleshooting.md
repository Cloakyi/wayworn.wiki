# <img src="https://cdn.modrinth.com/data/cached_images/ab222e2e712612b189883a9529567dcafdc602da.png" width="32" alt="Pixel ladybug icon"> Troubleshooting

Common problems and how to solve them.

## I see no marks

1. Press **H** and check that it says marks are shown. Hidden marks are still recorded.
2. Check the draw distance in the settings. Marks farther away are not drawn.
3. Marks appear only after steps on the ground. Walk a few blocks. Flying, swimming, riding and spectator mode make none.
4. Check that recording is on in the settings, or press your recording key.
5. Make sure the mod is loaded: it should appear in the mod list and under *Options › Controls › Key Binds*.

## Marks are hard to see

The Earth colour is dark brown and blends in on purpose. Press **J** for Ice or Ember, or press **G** to make them glow.

## Marks don't glow with shaders

1. Press **G** and check that it says marks glow.
2. Check that Iris and a shader pack are active.
3. Try another pack. How strong an emissive glow looks depends on the pack.
4. Still wrong? Open a [compatibility report](https://github.com/Cloakyi/wayworn/issues/new?template=compatibility_report.yml) with the pack name and version.

## My marks are gone

- Marks are saved per world or server and per dimension. In another dimension you see that dimension's marks.
- Marks are tied to the world folder name or the server address. A renamed world, or a server reached through another address, starts fresh. The old files are still in `<gameDir>/wayworn/`.
- **Forget this place** in the settings deletes all marks of the current world and dimension.
- If a file was broken, Wayworn moved it aside as `*.bad` in the same folder and started fresh.

## A key does nothing

Another mod may use the same key. Look at *Options › Controls › Key Binds*, where conflicts are shown in red, and change the Wayworn key.

## The game crashes or the mod doesn't load

- Use a supported Minecraft version with Fabric Loader 0.20.0 or newer, and the Wayworn file made for your Minecraft version.
- Install Fabric API.
- Look for lines with `wayworn` in `logs/latest.log` and attach the file to a [bug report](https://github.com/Cloakyi/wayworn/issues/new?template=bug_report.yml).

## Still stuck?

[Bug report](https://github.com/Cloakyi/wayworn/issues/new?template=bug_report.yml) · [Discord](https://discord.gg/suwEMTC9b7) · [support@cloaki.de](mailto:support@cloaki.de)

<br>

| | |
|:---|---:|
| [‹ Compatibility](Compatibility) | [FAQ ›](FAQ) |
