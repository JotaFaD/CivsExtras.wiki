CivsExtras adds a custom effect that lets regions play a sound when they upkeep.
## Parameters
1. **name:** A [Spigot Sound](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html) constant.
2. **volume:** A value between 0.0 and 1.0 specifies the volume of the sound. Values above 1.0 do not make the sound louder, but extend its range.
3. **pitch:** A value between 0.0 and 1.0. Specifies the pitch of the sound.
## Usage
Add the `sound: name, volume, pitch` effect to Civs configuration for that region and reload Civs.
```yaml
effects:
  - sound:BLOCK_NOTE_BLOCK_BELL, 1.0, 1.0
```