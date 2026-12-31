---
title: Particles
prev: false
next: false
---

# Particles
Particles can be used to add detail to maps, such as flowing sewer pipes, or smoke. The `Particles` field is an array containing objects, each defining one particle spawner. Maps can spawn up to 32767 particles at once.

## Fields

**Inherit** `<string>`<br />
Copy fields from another particle spawner Name. Setting any additional fields overrides the inherited values for this particle spawner. Optional.

**Name** `<string>`<br />
Name of particle spawner. Used when copying values using `Inherit`. Optional.

**Type** `<string>`<br />
How the spawned particles should behave. Values include:

* `"physical"`: Ricochet, strong friction, gravity
* `"skid"`: Ricochet, low friction, no gravity
* `"smoke"`: Ricochet, medium friction, no gravity, velocity reduces over time
* `"soltrium"`: Phases through walls, no gravity; likely used when a voxel with the `explosive` attribute explodes

::: info
The `smoke` particle type has a hardcoded color and size.
:::

**Amount** `<integer>`<br />
Amount of particles to spawn on an interval.

**Interval** `<integer>`<br />
Frequency of particle spawns in milliseconds.

**Positions** `<array>`<br />
Array of float [`<position>`](types/position.md)s for instances of this particle spawner.

**Block** `<array>`<br />
Array of integer [`<position>`](types/position.md)s specifying a map-spawned block that must never be broken for the instance at the equivalent array index in `Positions` to spawn. Optional.

**OffsetType** `<string>`<br />
Spawn particles in randomly inside of a shape around each Position. Optional. Values include:

* `"none"`
* `"box"`
* `"sphere"`

**Offset** `<array>`<br />
Array of three floats defining how big the offset shape is on each axis.

**Clumped** `<boolean>`<br />
If true, on every spawn, all particles are spawned in one random spot in the offset shape, rather all particles spawning in their own random spots in the offset shape. Each particle still has random velocity. Optional.

**Velocity** `<array>`<br />
Array of three floats defining base velocity on each axis. Velocity is VERY strong, < 0.1 is often enough.

**Deviation** `<array>`<br />
Array of three floats defining the maximum variation of each particle's base velocity on each axis. Formula is: `<Velocity> + (random value between -Deviation and Deviation)`.

**Colour** [`<rgba>`](types/rgba.md)<br />
RGB colour of the particle, with A representing bloom strength.

**Lifetime** `<object>`<br />
Object containing the `Min`imum and `Max`imum lifetime of any particle spawn in milliseconds. Lifetime is evenly spread out to every particle in each spawn. Applies to `physical` and `skid` types only.

**Decay** `<object>`<br />
Object containing the `Min`imum and `Max`imum decay factor for the scale of any particle spawn in float percent per frame. Decay is evenly spread out to every particle in each spawn. Applies to `soltrium` type only.

**Scale** `<float>`<br />
The scale of all particles from this particle spawner in voxels.

## Example

```json
"Particles": [
    {
        "Name": "Example particle",
        "Type": "physical",

        "Amount": 2,
        "Interval": 50,

        "Positions": [
            [ 10.0, 10.0, 10.0 ],   
        ],

        "OffsetType": "none",
        "Offset": [ 0.0, 0.0, 0.0 ],
        "Clumped": false,

        "Velocity": [ 0, 0.005, 0.01 ],
        "Deviation": [ 0.005, 0.002, 0.001 ],

        "Lifetime": {
            "Min": 500,
            "Max": 1000
        },

        "Colour": [ 255, 100, 0, 255 ],
        "Scale": 0.1
    },
    // Add more particle spawners...
]
```
