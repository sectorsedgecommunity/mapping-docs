---
title: JSON file
prev: false
next: false
---

# JSON file
The `json` file in a map contains critical information about the map. This includes block textures, skybox information, team spawns, game mode parameters, and more.

## Tips
+ Sector's Edge does not care about code comments, so feel free to annotate your map JSON file
+ Use official maps' `json` files as reference for what you can and can't do.
+ You can use `\n` in the map description to start a new line.
  - This is useful if you want to add additional sections to the map details.
  - An example of this can be `\nCreated by: username1, username2` to the end of the map description to credit who created the map.

## Limitations
* Rush, Breakthrough, and Control Shift game modes require at least 2 stages/zones.
* Breakthrough and Control Shift game modes cannot be seperated.
* Gun Game, Team Deathmatch, and Free for all game modes cannot be seperated and are always available on a map.
* Only the Steam version of Sector's Edge supports uploading to the Steam Workshop.
* You cannot upload a map to the Steam Workshop without a `preview.jpg`.
* `preview.jpg` must be less than 1MB to upload to the Steam Workshop.

### Example json file
[map_template.json](/map_template.json)