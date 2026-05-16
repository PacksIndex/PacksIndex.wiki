# 🛠 Resource Pack Troubleshooting & FAQ

Resource pack issues are usually much simpler than they first appear. Most problems come from incorrect file paths, broken JSON formatting, wrong namespaces, capitalization mistakes, or Minecraft caching old files. Even experienced creators constantly run into these problems because Minecraft’s resource system is extremely strict.

### Resource Pack Does Not Show In-Game

If a pack does not appear in Minecraft, the problem is usually the folder structure or `pack.mcmeta`. Your pack should immediately contain `assets`, `pack.mcmeta`, and optionally `pack.png`. Minecraft will not load packs that are nested inside extra folders.

Correct structure:

```text
MyPack/
├── assets/
├── pack.mcmeta
└── pack.png
```

A broken `pack.mcmeta` file can also prevent the pack from loading entirely. Even one missing comma or bracket is enough to invalidate it.

### “Incompatible” Resource Pack Warning

This warning is usually caused by an outdated `pack_format` value. It does not always mean the pack is broken — only that the version number does not match the Minecraft version currently being used.

Example:

```json
{
  "pack": {
    "pack_format": 61,
    "description": "My Pack"
  }
}
```

Minecraft updates frequently change pack formats, especially between major versions.

### Purple and Black Textures

Purple and black textures mean Minecraft failed to locate or load a texture. This is commonly caused by incorrect paths, capitalization issues, broken PNG files, or invalid model references.

Minecraft paths are case-sensitive. For example:

```text
diamond_sword.png
```

is different from:

```text
Diamond_Sword.png
```

A single capital letter can break the texture entirely.

### Models Not Loading

Broken models are almost always caused by invalid JSON, incorrect parent paths, or missing textures. Minecraft will fail silently in many cases, making these issues harder to locate.

Example of a valid parent:

```json
"parent": "item/generated"
```

Even a tiny typo such as `"items/generated"` instead of `"item/generated"` prevents the model from loading.

### Custom Model Data Does Nothing

If Custom Model Data appears broken, verify that:
- The item JSON exists
- The command matches the JSON setup
- The namespace is correct
- The model path exists
- The float, string, or flag values match exactly

In newer versions, many creators accidentally mix older predicate systems with the newer item component system.

### Sounds Do Not Play

Sound issues are commonly caused by missing `sounds.json` entries, invalid paths, unsupported formats, or stereo audio. Minecraft only supports `.ogg` files, and mono audio is strongly recommended for proper positional playback.

Example:

```json
{
  "custom.click": {
    "sounds": [
      "custom/click"
    ]
  }
}
```

Remember that `.ogg` is omitted inside `sounds.json`.

### Fonts Not Working

Custom fonts usually fail because of incorrect provider formatting, broken bitmap paths, or Unicode conflicts. Font JSON files belong inside:

```text
assets/<namespace>/font/
```

while language files belong in:

```text
assets/<namespace>/lang/
```

Many creators also confuse Unicode systems with actual font systems, even though they function differently internally.

### Animations Not Playing

Animated textures require a matching `.mcmeta` file with the exact same name as the texture.

Correct:

```text
stone.png
stone.png.mcmeta
```

Incorrect naming or invalid frame timing will stop the animation completely.

### Emissives and Mod Features Not Working

Features such as emissive textures, CIT, ETF, or EMF are not vanilla Minecraft systems. These rely on OptiFine or Fabric alternatives such as:
- CIT Resewn
- ETF
- EMF
- Continuity
- Animatica

A pack built for OptiFine will often partially fail on Fabric without replacement mods.

### ZIP Packs Not Loading

A ZIP pack must immediately contain `assets` and `pack.mcmeta` when opened. One of the most common mistakes is compressing the outer folder instead of the contents inside it.

Correct ZIP structure:

```text
pack.zip
├── assets/
├── pack.mcmeta
└── pack.png
```

### Pack Changes Not Updating

Minecraft aggressively caches resource packs. Often the files are correct, but Minecraft simply has not refreshed them yet. Reload resource packs using:

```text
F3 + T
```

If the issue persists, fully restart the game.

### JSON Errors

JSON formatting errors are one of the largest causes of broken packs. Missing commas, extra commas, invalid quotation marks, and unclosed brackets all immediately break parsing.

Broken:

```json
{
  "parent": "item/generated"
  "textures": {
```

Correct:

```json
{
  "parent": "item/generated",
  "textures": {
```

Minecraft’s error logs are often vague, so locating the exact mistake can take time.

### Minecraft Crashes When Loading the Pack

Crashes are usually caused by corrupted textures, invalid JSON, recursive model references, massive resolutions, or mod conflicts. When this happens, check:

```text
.minecraft/logs/latest.log
```

The log usually contains the exact file that failed to load.

### Why Minecraft Ignores Files

Minecraft is extremely strict about:
- File extensions
- Capitalization
- Folder paths
- Namespaces

Windows hiding file extensions causes many accidental mistakes such as:

```text
diamond.png.png
```

which appears visually identical to a normal PNG file.

### Performance Problems

Very high-resolution packs, excessive animations, large sound files, emissives, and poorly optimized models can heavily impact performance. Higher resolutions dramatically increase VRAM usage, especially when combined with shaders.

### Final Notes

Most resource pack troubleshooting comes down to pattern recognition. Over time, you begin noticing the same issues repeatedly: incorrect paths, broken JSON, wrong namespaces, version mismatches, and capitalization problems.

Many “complex” problems are ultimately caused by one missing character somewhere in the pack.