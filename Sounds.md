# 🔊 Sounds

Sounds are one of the most important parts of a resource pack.  
Unlike textures or models, sounds are event-based, meaning they only play when triggered by something in-game such as combat, ambience, UI interactions, music, block breaking, and more.

Minecraft allows you to:
- Replace vanilla sounds
- Add custom sounds
- Create entirely new sound events

This is heavily used in RPG packs, horror packs, PvP packs, adventure maps, and server resource packs.

### Requirements

Minecraft only supports `.ogg` audio files.  

Sounds should also use mono audio. Stereo files can cause:
- Broken positional audio
- One-sided playback
- Incorrect distance fading

### Folder Structure

Sounds are stored in:

```text
assets/<namespace>/sounds/
```

Example:

```text
assets/minecraft/sounds/
```

Recommended organization:

```text
sounds/ui/
sounds/music/
sounds/weapons/
sounds/ambient/
```

### Replacing Vanilla Sounds

To replace a vanilla sound, use the exact same path and filename.

Example:

```text
assets/minecraft/sounds/random/explode.ogg
```

This replaces Minecraft’s default explosion sound.

### Adding Custom Sounds

Custom sounds require:
1. An `.ogg` file
2. A `sounds.json` entry

Example sound file:

```text
assets/minecraft/sounds/custom/bell.ogg
```

### sounds.json

`sounds.json` registers sound events and tells Minecraft where sounds are located.

Location:

```text
assets/minecraft/sounds.json
```

Example:

```json
{
  "custom.bell": {
    "sounds": [
      "custom/bell"
    ]
  }
}
```

- `"custom.bell"` is the sound event ID  
- `"custom/bell"` points to the sound file  
- `.ogg` is omitted automatically

### Playing Sounds

Custom sounds can be played using `/playsound`.

```minecraft
/playsound minecraft:custom.bell master @a
```

Format:

```text
/playsound <sound> <source> <targets>
```

### Sound Categories

Minecraft separates sounds into categories such as:
- `master`
- `music`
- `record`
- `block`
- `hostile`
- `player`
- `ambient`
- `voice`

These categories control volume sliders, grouping, and sound priority.

### Multiple Variations

A single sound event can contain multiple sound files.

```json
{
  "custom.hit": {
    "sounds": [
      "custom/hit1",
      "custom/hit2",
      "custom/hit3"
    ]
  }
}
```

Minecraft randomly selects one variation each time the sound plays. This is commonly used for footsteps, combat sounds, ambience, and UI effects.

### Volume and Pitch

Individual sounds can modify their volume and pitch directly inside `sounds.json`.

```json
{
  "custom.machine": {
    "sounds": [
      {
        "name": "custom/machine",
        "volume": 0.8,
        "pitch": 1.2
      }
    ]
  }
}
```

### Streaming Music

Long music tracks should use streaming.

```json
{
  "custom.music": {
    "sounds": [
      {
        "name": "custom/music_track",
        "stream": true
      }
    ]
  }
}
```

This prevents large audio files from being fully loaded into memory.

### Common Issues

#### Sound Does Not Play
Usually caused by:
- Incorrect paths
- Missing `sounds.json`
- Invalid JSON formatting
- Unsupported file formats

#### Sound Plays Incorrectly
Usually caused by:
- Stereo audio
- Corrupted `.ogg` files
- Incorrect export settings

#### Changes Do Not Update
Reload the resource pack using:

```text
F3 + T
```

### Recommended Tools

Popular audio editors include:
- Audacity
- REAPER
- Adobe Audition
- FL Studio

Most can export directly to `.ogg`.

### Final Notes

Good sound design dramatically improves immersion. Even small changes like cleaner ambience, better UI clicks, or custom combat sounds can completely change how Minecraft feels to play.