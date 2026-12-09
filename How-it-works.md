# <img src="https://cdn.modrinth.com/data/cached_images/501bc86a5da826baf1660f0e99878f8adc064e8b.png" width="32" alt="Pixel check mark icon"> How it works

How Wayworn records your steps, counts visits, saves them and draws them.

## Recording steps

Wayworn watches how far you move on the ground each tick. Every 0.75 blocks, which is close to a Minecraft walking step, one foot touches the ground. The feet alternate, left and right, 0.14 blocks to the side of your centre. The mark points the way you walk, which differs from where you look when you walk sideways or backwards.

The mark goes on the block just below the sole of that foot. For slabs, snow layers and carpets that is the block itself. If the foot hangs over an edge, the block you stand on carries it instead. Marks sit on top of the block, up to 1.5 blocks high, so fences and walls work too.

No marks are made when you:

- fly, swim or ride something
- are in spectator mode
- are in the air
- teleport (a jump of more than 4 blocks in one tick)
- turned recording off

Only your own steps are recorded. Other players leave nothing, and nothing is sent to the server.

## Visits

A block keeps one mark, and the last step on it wins: the mark takes the position and direction of that step. The block also counts visits. A new visit counts when the last step on that block is more than 3 seconds old, so walking once over a block is one visit, not several.

| Visits | Strength |
|---|---|
| 1 | Faint, about 40 % |
| 10 or more | Full |

In between the strength grows evenly. After 10 visits there is no visible difference, so the count only matters up to there.

## Storage

Marks are saved per world or server, and per dimension, in your game folder:

```
<gameDir>/wayworn/<world or server>/<dimension>.bin
```

- In singleplayer the folder is named after the save folder. On a server it is named after the address you connect with, because that is the only name that stays the same between sessions.
- File names are lower case and get a short hash of the original name, so "My World" and "My_World" stay apart.
- Wayworn saves every minute while you play and when you leave the world or close the game. Files are written to a temporary file first and then moved, so a crash does not leave half a file.
- A file that can't be read is moved aside as `*.bad` and Wayworn starts fresh. Your old data stays next to it.
- A mark takes 14 bytes on disk. The limit is 150,000 marks per dimension. Reaching it takes hundreds of hours of walking. Past it, the marks farthest from you are trimmed first, and single visits go before busy paths. If that is not enough, whole far chunks are dropped.

Settings, colours and the current profile are not part of these files. They live in `config/wayworn.properties` (see [Usage](Usage)).

## Drawing

Marks are drawn as flat squares, 0.3 blocks wide, lined up with the block grid and centred on the last foot position. They sit a hair above the surface so they don't flicker.

- Only chunks within the draw distance are looked at, and then only marks within that distance. The default is 64 blocks, you can pick 32 to 256.
- If a block was broken or replaced by air since, its mark is not drawn.
- In normal mode marks use the light of the world, so they darken the ground like real tracks and are dark in dark places.

## Glow with shaders

In glow mode the marks are drawn fully bright, whatever the light. Wayworn uses the render type that vanilla draws spider eyes with. [Iris](https://modrinth.com/mod/iris) gives that type its own program, so shader packs treat the marks as emissive and they shine like a torch.

Details:

- The strength of a mark (its visits) and the **Glow strength** setting decide how strongly it covers the ground. The **Glow colour** setting decides how much of the profile colour stays; the rest goes towards white, like a bright light looks pale. At 75 %, the default, the colour is lightened by a quarter, so even Earth stays readable.
- Above 100 % glow strength, Wayworn draws a second layer just under each mark with the render type vanilla uses for a charged creeper's aura. That type adds its colour to what is already on screen instead of covering it, so the mark becomes brighter than the ground under it. This is what makes marks easy to see by day. At 300 % the added light is twice the glow colour.
- The marks glow, but they do not light up the blocks around them.

<img src="https://raw.githubusercontent.com/Cloakyi/wayworn/main/docs/images/glow-night-shaders.png" width="560" alt="Glowing blue marks on dark ground at night with a shader pack">

## Version differences

Wayworn draws in the same place on every version. On 26.x it uses Fabric's world render event. On 1.21.11 it uses the point right before entities are queued, so the marks go into the same frame queue. Code that differs between versions is in `versions/compat/`.

<br>

| | |
|:---|---:|
| [‹ Usage](Usage) | [Compatibility ›](Compatibility) |
