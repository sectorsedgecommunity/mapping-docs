---
title: Sounds
prev: false
next: false
---

# Sounds
Sounds are a small but important part of a map. If no sounds are playing, the map can feel empty and unsettling. Ambient sounds are automatically muffled if a player is deemed to be indoors. You can how far indoors the game believes you to be by opening the Info Overlay.

## AmbienceSound
**AmbienceSound** `<list>`<br />
Multiple ambient sounds can play at different altitudes.

```json
"AmbienceSound": [
    {
        "Type": "wind", // <sound>
        "Steps": [
            {
                "Altitude": 0, // Y coordinate
                "Volume": 0.3 // 0.0-10.0
            }
        ]
    }, // add more...
]
```

## UnderwaterSound
**UnderwaterSound** [`<sound>`](../types/sound.md)<br />
Some snowy official maps use `underwatercold`. Defaults to `underwater`. See table above for available sounds.