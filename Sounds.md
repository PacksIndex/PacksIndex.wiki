# Sounds

Sounds are one of the most important systems in Minecraft resource packs.  
Unlike textures or models, sounds are event-based. They are triggered by actions in-game such as walking, opening inventories, breaking blocks, entity actions, ambience, music, UI interactions, and more.

Minecraft allows you to:
- Replace existing vanilla sounds
- Add completely custom sounds
- Create custom sound events for maps, servers, or plugins

Because of this, sound design is heavily used in:
- RPG packs
- Horror packs
- PvP packs
- Adventure maps
- Server resource packs
- Immersive UI systems

---

# Requirements

Minecraft only supports specific audio formats and settings.

## Supported File Format

All sound files must use:

```text
.ogg
```

Minecraft does not support:
- `.mp3`
- `.wav`
- `.flac`

---

# Mono Audio Requirement

Minecraft works best with:

```text
Mono audio
```

Stereo audio can cause:
- Incorrect positional audio
- Sounds only playing in one ear
- Broken distance fading
- Directional issues

Mono audio allows Minecraft to properly position sounds in 3D space.

---

# Folder Structure

Sounds are stored inside:

```text
assets/<namespace>/sounds/
```

Example:

```text
assets/minecraft/sounds/
```

You can organize sounds into folders however you want.

Example:

```text
assets/minecraft/sounds/custom/
assets/minecraft/sounds/ui/
assets/minecraft/sounds/weapons/
```

---

# Replacing Vanilla Sounds

To replace an existing Minecraft sound, use the exact same sound path and filename as vanilla.

Example:

```text
assets/minecraft/sounds/random/explode.ogg
```

This replaces the default explosion sound.

---

# Adding Custom Sounds

Custom sounds require:
1. The `.ogg` file
2. A `sounds.json` entry

Example file:

```text
assets/minecraft/sounds/custom/bell.ogg
```

---

# sounds.json

`sounds.json` registers sounds so Minecraft can use them.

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

---

# Understanding Sound Paths

This line:

```json
"custom/bell"
```

points to:

```text
assets/minecraft/sounds/custom/bell.ogg
```

Do NOT include:
- `.ogg`
- `sounds/`

Minecraft automatically handles those.

---

# Playing Custom Sounds

Custom sounds can be played using commands.

Example:

```mcfunction
/playsound minecraft:custom.bell master @a
```

Format:

```text
/playsound <sound> <source> <targets>
```

---

# Sound Categories

Minecraft separates sounds into categories.

Common categories include:
- `master`
- `music`
- `record`
- `weather`
- `block`
- `hostile`
- `neutral`
- `player`
- `ambient`
- `voice`

These categories control:
- Volume sliders
- Audio grouping
- Priority handling

---

# Multiple Variations

A sound event can contain multiple sound files.

Example:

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

Minecraft randomly chooses one each time.

This is commonly used for:
- Footsteps
- Weapon impacts
- Ambient sounds
- UI clicks

---

# Volume and Pitch

You can customize individual sounds directly in `sounds.json`.

Example:

```json
{
  "custom.machine": {
    "sounds": [
      {
        "name": "custom/machine",
        "volume": 0.7,
        "pitch": 1.2
      }
    ]
  }
}
```

---

# Streaming Music

Long music tracks should use streaming.

Example:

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

This prevents large tracks from being fully loaded into memory.

---

# Common Issues

## Sound Does Not Play

Usually caused by:
- Incorrect path
- Missing `sounds.json`
- Wrong namespace
- Invalid JSON formatting
- Using unsupported file formats

---

## Sound Plays But Is Broken

Usually caused by:
- Stereo audio
- Corrupted `.ogg`
- Incorrect export settings

---

## Minecraft Ignores Changes

Try:
```text
F3 + T
```

This reloads the resource pack without restarting the game.

---

# Recommended Audio Tools

Popular programs for creating and editing `.ogg` files:

- Audacity
- REAPER
- Adobe Audition
- FL Studio

Most editors can export directly to `.ogg`.

---

# Best Practices

## Keep File Names Clean

Use:
```text
ui_click.ogg
weapon_hit.ogg
```

Avoid:
```text
FINAL_sound_v2_REAL.ogg
```

---

## Organize Sounds Properly

Large packs should separate sounds into folders.

Example:

```text
sounds/ui/
sounds/weapons/
sounds/music/
sounds/ambient/
```

---

## Use Variations

Repeated identical sounds become noticeable very quickly.

Even small pitch differences can make sounds feel more natural.

---

# Final Notes

Sound design is one of the fastest ways to make a resource pack feel professional.

Even simple changes like:
- Better UI clicks
- Cleaner ambience
- Improved combat sounds
- Custom music

can completely change how Minecraft feels to play.

Many modern packs rely heavily on sound design to create immersion, atmosphere, and identity.