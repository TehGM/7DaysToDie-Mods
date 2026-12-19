# 7DTD Mod: Less Enemy Animals
Reduces spawn rates of enemy animals on map. They still spawn, as they're useful as an challenge, but I found them annoying, so decided to make such occurences less common.

Spawn rates of zombies, hordes, neutral animals and enemy animals in buildings are not changed.

### Value changes
Note: original values are per 7 Days to Die V3.5.0.

| Biome | Spawn | Respawn delay (days) |
| :---- | :---- | :---: |
| Pine Forest | Night | 2.9 -> 3.7 |
| Burnt Forest | Any time | 2.8 -> 3.6 |
| Burnt Forest | Night | 2.2 -> 2.8 |
| Burnt Forest | Vultures, night | 2.2 -> 2.8 |
| Desert | Any time | 3.1 -> 3.5 |
| Desert | Vultures, any time | 3.1 -> 3.5 |
| Desert | Night | 1.8 -> 2.1 |
| Wasteland | Any time | 0.9 -> 1.9 |
| Wasteland | Night | 0.6 -> 1.6 |
| Snow | Any time | 2.6 -> 2.9 |
| Snow | Night | 1.6 -> 1.8 |

Spawn counts are unchanged.

#### Customizing
If you want to further change values, simply change values in [Config/spawning.xml](Config/spawning.xml) file after you've installed the mod.

The `respawndelay` values are lists, in order: Default, Very Slow, Slow, Normal, Fast, Very Fast. They match the respawn settings in sandbox options.

## License
Copyright (c) 2020 TehGM 

Licensed under [MIT License](../LICENSE).