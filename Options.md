This page lists out and describes the options this mod provides

# Accessing the options

<details open>
<summary>Versions before 1.0.0</summary>
On MinecraftForge and NeoForge Legacy the config is accessible in-game without any mods.

On Fabric, you must install [ModMenu] to view the config in-game.
</details>

<details>
<summary>Version 1.0.0 and after (in-development)</summary>
On MinecraftForge and NeoForge Legacy the config is accessible in-game after installing [Cloth Config].

On Fabric, you must install [ModMenu] and [Cloth Config] to view the config in-game.
</details>

# List of all options

## Main group

### Enabled

**Boolean (true or false):**  
If false, disables the mod entirely. If you are using a mod that is causing problems combined with Create: Train Perspective, this option may not allow them to work together.

Defaults to true.

### Enable Leaning

**Boolean (true or false):**  
If false, disables the mod's "leaning functionality". This helps pin the camera so that riding a train is more immersive.

When the train the player is riding traverses a slope, the mod will shift the camera backwards and turn up to compensate. The mod refers to this as "leaning" because of how it appears without the train present.

Defaults to true. No effect if Enabled is false.

### Enable Rolling

**Boolean (true or false):**  
If false, disables the mod's rolling functionality, which applies roll when the player/entity looks to the side while the train they're riding is on a slope.

Defaults to true. No effect if any of Enabled or Enable Leaning are false.

## Multiplayer

### Apply mod to others

**Boolean (true or false):**  
If false, prevents the mod from applying the perspective changes to other players. This only directly affects leaning, as the actual turning is done client-side.

Defaults to true. No effect if any of Enabled or Enable Leaning are false.

## Advanced

Don't change these if you just want things to work! (do change them if you're looking for _lots_ of fun)

### Leaning Magnitude

**Number:**  
Values higher than one will cause the mod to over-do the leaning effect, while values less than one will cause the mod to under-do the leaning effect.

Defaults to 1.0. No effect if any of Enabled or Enable Leaning are false.

### Rolling Magnitude

**Number:**  
Values higher than one will cause the mod to over-do the rolling effect, while values less than one will cause the mod to under-do the rolling effect.

Defaults to 1.0. No effect if any of Enabled, Enable Leaning, or Enable Rolling are false.

### Apply mod to non-player entities

**Boolean (true or false):**  
If false, prevents the mod from applying lean to non-player entities, such as pigs and zombies. This effect is only client-side.

Defaults to true. No effect if any of Enabled or Enable Leaning are false.

### Blocked entities

**List of string:**
Add entity ids to this list to prevent the mod from applying lean to them.

Defaults to an empty list. No effect if any of Enabled, Enable Leaning, or "Apply mod to non-player entities" are false.

## Debug features

Shows information in the action bar about the internals of the mod. Primarily useful for working on the mod itself.

**Enabling multiple options in this category is probably a bad idea!**

### Show Standing Transformations

**Boolean (true or false):**  
Shows translations used to transform the player while standing on a train. (X, Y, Z)

### Show Value Scales

**Boolean (true or false):**  
Shows scalars used to scale leaning and yaw after leaving a train. (CURRENT, LAST)

[ModMenu]: https://modrinth.com/mod/modmenu
[Cloth Config]: https://modrinth.com/mod/cloth-config