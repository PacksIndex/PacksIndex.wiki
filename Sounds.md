# 🔊 Sounds

Sounds are a major part of Minecraft resource packs.  
Unlike textures or models, sounds are event-based and play during gameplay actions such as breaking blocks, opening GUIs, ambience, combat, music, and more.

Minecraft allows you to:
- Replace vanilla sounds
- Add custom sounds
- Create entirely new sound events

This is heavily used in:
- RPG packs
- Horror packs
- PvP packs
- Server resource packs
- Adventure maps

---

# Requirements

### Supported Format
Minecraft only supports:

```text
.ogg
```

Unsupported formats:
- `.mp3`
- `.wav`
- `.flac`

---

### Mono Audio
Minecraft sound files should use:

```text
Mono audio
```

Stereo audio can cause:
- Broken positional audio
- One-sided playback
- Incorrect distance fading

Mono allows Minecraft to properly position sounds in 3D space.

---

# Folder Structure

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

---

# Replacing Vanilla Sounds

To replace a vanilla sound, use the exact same path and filename.

Example:

```text
assets/minecraft/sounds/random/explode.ogg
```

This replaces Minecraft’s default explosion sound.

---

# Adding Custom Sounds

Custom sounds require:
1. An `.ogg` file
2. A `sounds.json` entry

Example file:

```text
assets/minecraft/sounds/custom/bell.ogg
```

---

# sounds.json

`sounds.json` registers sound events.

Location:

```text
assets/minecraft/sounds.json
```

### Example
```json
{
  "custom.bell": {
    "sounds": [
      "custom/bell"
    ]
  }
}
```

- `"custom.bell"` = sound event ID  
- `"custom/bell"` = path to the sound file  
- Do not include `.ogg`

---

# Playing Sounds

Custom sounds can be played using commands.

```minecraft
/playsound minecraft:custom.bell master @a
```

Format:

```text
/playsound <sound> <source> <targets>
```

---

# Sound Categories

Minecraft separates sounds into categories such as:
- `master`
- `music`
- `record`
- `block`
- `hostile`
- `player`
- `ambient`
- `voice`

These control:
- Volume sliders
- Audio grouping
- Sound priority

---

# Multiple Variations

A single sound event can contain multiple files.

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

Minecraft randomly selects one each time the sound plays.

Useful for:
- Footsteps
- Weapon impacts
- UI clicks
- Ambient effects

---

# Volume and Pitch

Individual sounds can modify:
- Volume
- Pitch
- Streaming behavior

### Example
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

---

# Streaming Music

Large music tracks should use streaming.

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

This prevents long audio from fully loading into memory.

---

# Common Issues

### Sound Does Not Play
Usually caused by:
- Wrong path
- Missing `sounds.json`
- Invalid JSON
- Unsupported file format

### Sound Plays Incorrectly
Usually caused by:
- Stereo audio
- Corrupted `.ogg`
- Incorrect export settings

### Changes Do Not Update
Reload the pack using:

```text
F3 + T
```

---

# Recommended Tools

Popular audio editors:
- Audacity
- REAPER
- Adobe Audition
- FL Studio

Most can export directly to `.ogg`.

---

# Final Notes

Good sound design dramatically improves immersion.

Even simple changes like:
- Better UI clicks
- Cleaner ambience
- Custom music
- Improved combat sounds

can completely change how Minecraft feels to play.