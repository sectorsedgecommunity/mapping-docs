---
title: BlockTexturesV2
prev: false
next: false
---

# BlockTexturesV2
BlockTexturesV2 is an array containing objects, each defining one index, aka block type, and its configuration. Sector's Edge and MagicaVoxel can handle up to 255 indices. There cannot be two or more indices with duplicate configuration.

## Fields
**Note** `<string>`<br />
Not an actual field, but is frequently used in newer official maps to describe an index to the mapper. Optional.

**Name** `<string>`<br />
Name of texture to use. Optional if any HSL/HSLA/RGB/RGBA value is set.

**Index** `<integer>`<br />
Determines which index in MagicaVoxel corresponds to this texture.

**Offset** `<vector3>`<br />
Per-axis offset for the texture. Used to align things like crate and train textures.

**HSL** [`<hsl>`](types/hsl.md)<br />
Hue/saturation/lightness shift.

**HSLA** [`<hsla>`](types/hsla.md)<br />
Hue/saturation/lightness shift, and alpha.

**RGB** [`<rgb>`](types/rgb.md)<br />
RGB value. Recommended for use with flat color indices.

**RGBA** [`<rgba>`](types/rgba.md)<br />
RGBA value. Recommended for use with transparent indices.

**Size** `<integer>`<br />
Controls the width, height and depth of the texture.

**Attributes** `<string>`<br />
Space-seperated list of special effects. Values include:

* `"conductor"`: Immediately destroys any connected voxels of the same index.
* `"explosive"`: Explodes when broken; uses `ExplosionRadius` as the radius. Can be detonated by any attached voxels with the `conductor` attribute.
* `"floating"`: Allows this index and any connected voxels to float.
* `"ice"`: Adds a distortion effect when looking through index.
* `"invincible"`: Makes index impossible to break.
* `"light-fade"`: Light source attached to the voxel that fades away when the voxel is broken rather than being immediately removed.
* `"light-on-<brightness>"`: Regular light source attached to the voxel. `<brightness>` is a float defining the brightness of the light. <1.0 is recommended.
* !`"meteor"`: Unusable, was previously used in Salvage for the falling meteors.
* `"transparent"`: Makes index translucent. Must use a color field to control color.

**ExplosionRadius** `<integer>`<br />
The radius of the explosion, in blocks. This is only used when the `explosive` attribute is set.

**Bloom** `<float>`<br />
How emissive the index is. 0.0-1.0.

**Health** `<integer>`<br />
How healthy the block is. 0-255.

**Armour** `<integer>`<br />
Subtracts received damage by this amount. A value for 4 is used for metal girders in most official maps. Negative values can be used to reveal non-standard digger outline colors.

**Damage** `<integer>`<br />
Amount of damage given to any player standing on the index. 1 is always used in official maps. Value must be positive.

**RushIndex** `<boolean>`<br />
If true, this index is invincible and is used for Rush Objective platforms. In the Rush gamemode, this index near Rush Objectives can grow random support beams, overriding any map-placed index. There can only be one Rush Index per map.

**TopDirection** `<string>`<br />
Rotation of the texture on the top/bottom faces of the index. Used for the Railway trains. Defaults to "up". Values include:

| Direction    | Angle |
|:------------:|:-----:|
| up (default) | 0°    |
| right        | 90°   |
| down         | 180°  |
| left         | 270°  |

<div style="justify-content: center; display: flex; margin-top:10px; font-size: 13px; margin-bottom: 40px">
<p align="center">
<img src="/sidedirection_example.png" alt="SideDirection set to right (pictured on right)"/>
<br/><i><code>signirridyne</code> texture with <code>SideDirection</code> set to <code>"right"</code> (on the right)</i>
</p></div>

**SideDirection** `<string>`<br />
Rotation of the texture on the side faces of the index. Defaults to "up". Values are identical to `TopDirection`.

## Textures list
<img src="/textures.png" alt="Textures list"/>

## Examples
Copy this into the `BlockTexturesV2` list.

### White light
```json
{
    "Note": "White light",
    "Index": 1,
    "Attributes": "light-on",
    "RGB": [255, 255, 255],
    "Bloom": 1
}
```

### Soltrium
```json
{
    "Note": "Explosive soltrium",
    "Index": 1,
    "Attributes": "explosive light-fade",
    "HSL": [ 0.5444, 1, 0.48 ],
    "Bloom": 1
}
```

### Glass
```json
{
    "Note": "Glass",
    "Index": 1,
    "Attributes": "transparent conductor",
    "RGB": [ 133, 184, 235 ]
}
```

### Railway/Subway/Reactor lasers
```json
{
    "Note": "Laser",
    "Index": 1,
    "HSL": [0.45, 0.4, 0.8],
    "Bloom": 1,
    "Damage": 1
}
```

### Crude 17x4 "Soltricoz" sign
Uses the `cratesoltec` texture. You will likely need to adjust the `Offset`.
```json
{
    "Note": "Soltricoz sign",
    "Index": 1,
    "Name": "cratesoltec",
    "Size": 47,
    "Offset": [ 23, 12, 0 ],
    "HSL": [ 0.45, 0.6, 0.4 ],
    "Health": 50,
    "Bloom": 0.2,
    "Attributes": "light-on-0.0001 conductor"
}
```

## Multiplayer fields
The server sends multiple fields which were previously undocumented.
```json
    // Default: No clue what this does.
    // ReceivedFromServer: Probably for loading maps if you have them saved to disk.
    // LayerID: No idea.
    // Custom: No clue what it does as well. Defaults to false.
{
    "Default": false,
    "ReceivedFromServer": true,
    "LayerID": 255,
    "Custom": false,
}
```
