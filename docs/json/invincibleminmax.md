---
title: InvincibleMin/Max
prev: false
next: false
---

# InvincibleMin and Max
InvincibleMin and Max define a volume that cannot have its existing voxels damaged or new voxels built. Official maps use `"InvincibleMin": [-1, 0, -1]` to make the bottom layer of the map invincible.

## Fields
**InvincibleMin** [`<position>`](types/position.md)<br />

**InvincibleMax** [`<position>`](types/position.md)

## Limitations
There is no way to make an invincible border around the map using `InvincibleMin`/`InvincibleMax`.
::: tip WORKAROUND
To make an invincible border, use a duplicate index with the `invincible` block attribute for every index in the invincible border.
:::
