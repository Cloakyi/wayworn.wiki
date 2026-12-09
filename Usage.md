# <img src="https://cdn.modrinth.com/data/cached_images/d982cde41463b81d29fdff97c71eb20de11fe38a.png" width="32" alt="Pixel lever icon"> Usage

Wayworn works without any setup. This page covers the keys, the settings and the config file.

## Keys

| Action | Default |
|---|---|
| Make footprints glow | **G** |
| Show or hide footprints | **H** |
| Next colour profile | **J** |
| Colour profile 1, 2, 3 | not bound |
| Pause or resume recording | not bound |
| Open Wayworn settings | not bound |

Each press shows a short message above the hotbar.

To change a key, open *Options › Controls › Key Binds* and scroll to the **Wayworn** category. Or click **Change keys...** in the Wayworn settings, which opens that screen at the Wayworn keys. Keys you change are saved by the game in `options.txt`, like all other keys.

The three profile keys are unbound so they never clash with keys from other mods. Bind them if you want to jump straight to one colour.

## Settings

Open the settings from [Mod Menu](https://modrinth.com/mod/modmenu) or with the key **Open Wayworn settings** once you bound it.

| Part | Setting | What it does |
|---|---|---|
| Look | **Footprints** | Shows or hides the marks. Hidden marks are still recorded |
| Look | **Glow** | Makes the marks shine, also in the dark and with shaders |
| Look | **Colour** | Picks the colour profile |
| Look | **Glow strength** | How strongly the marks shine in glow mode, 10 to 300 %. Low values are a faint shimmer; over 100 % the marks add light, so they stand out by day too |
| Look | **Glow colour** | How much of the profile colour the glow keeps, 0 to 100 %. Less turns it toward white light |
| Look | **Distance** | How far away marks are drawn: 32, 64, 96, 128, 192 or 256 blocks. Less is faster |
| Memory | **Recording** | Off keeps the old marks but adds no new ones |
| Memory | **Forget this place** | Deletes all marks in the current world and dimension, after a confirmation. This can't be undone |
| Keys | **Change keys...** | Opens the Wayworn keys in the key binds screen |

## Colour profiles

There are three profiles:

| Profile | Colour | Good for |
|---|---|---|
| Earth | `#3A2614` | Blends in like real tracks |
| Ice | `#48B4FF` | Stands out in dark caves, looks best glowing |
| Ember | `#FF8A2A` | Stands out in dark caves, looks best glowing |

Names and colours can be changed in the config file.

## Config file

Settings are stored in `config/wayworn.properties`:

```properties
visible=true
glowing=false
recording=true
profile=0
radius=64
glow.strength=100
glow.colour=75
profile1.name=Earth
profile1.color=#3A2614
profile2.name=Ice
profile2.color=#48B4FF
profile3.name=Ember
profile3.color=#FF8A2A
```

- `profile` is the current profile, counted from 0.
- Colours are hex, with or without the `#`. A colour that can't be read is ignored.
- `glow.strength` is 10 to 300, `glow.colour` 0 (white) to 100 (pure colour). The glow settings are greyed out while glow mode is off.
- `radius` is in blocks. A value that is not one of the choices snaps to the closest one.

Close the game before you edit the file, because changes in game overwrite it.

## Languages

English and German, following your game language.

<br>

| | |
|:---|---:|
| [‹ Installation](Installation) | [How it works ›](How-it-works) |
