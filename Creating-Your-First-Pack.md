# How to Make Your First Resource Pack (Minecraft 1.21.11)

This guide will take you from **zero to your first working 3D model** in Minecraft. For demonstration, we’ll make a **3D apple**.

---

## 1. Preparing Your Workspace

1. **Open your resource packs folder**:
   - **Easiest way:** In Minecraft, go to **Options → Resource Packs → Open Pack Folder**.
   - **Alternative (manual)**:
     - Windows: `C:\Users\<YourName>\AppData\Roaming\.minecraft\resourcepacks`
     - Mac: `~/Library/Application Support/minecraft/resourcepacks`
     - Linux: `~/.minecraft/resourcepacks`

2. **Create a new folder** for your resource pack.  
   Example: `MyFirstPack`  
   This folder will contain all textures, models, and the metadata file.

---

## 2. Creating the `pack.mcmeta` File

For a modern Minecraft 1.21.11 pack, your `pack.mcmeta` should look like this:

```json
{
  "pack": {
    "pack_format": 15,
    "description": [
       "My First Resource Pack"
    ],
    "supported_formats": {
      "min_inclusive": 15,
      "max_inclusive": 999
    },
    "min_format": 15,
    "max_format": 999
  }
}
```

- Save this file as **`pack.mcmeta`** inside your resource pack folder (`MyFirstPack`).  
- This is all you need for a simple beginner pack.

> **Tip for older/alternate formats:**  
> Packs for Minecraft before the modern system sometimes use a single `"pack_format"` number without `supported_formats`. For learning purposes, this can be ignored unless targeting legacy versions.

---

## 3. Folder Structure

Create the following folder layout inside `MyFirstPack`:

```
MyFirstPack/
├─ pack.mcmeta
├─ assets/
│  └─ minecraft/
│     ├─ models/
│     │  └─ item/
│     │     └─ (your model's JSON will go here)
│     └─ textures/
│        └─ item/
│           └─ (your model's PNG will go here)
```

- `models/item/` → holds your model JSON files.  
- `textures/item/` → holds PNG textures used by the models.  

**Important:** Filenames are **case-sensitive**.

---

## 4. Exporting Your Blockbench Model

1. Open your apple in **Blockbench**.
2. Go to **File → Export → Export Java Model**.
3. Save the model as `apple.json` in `assets/minecraft/models/item/`.
4. Save the texture as `apple.png` in `assets/minecraft/textures/item/`.

> Make sure the texture filename matches what your model references.

---

## 5. Linking the Model to Minecraft

Example `apple.json`:

```json
{
  "parent": "item/generated",
  "textures": {
    "layer0": "minecraft:item/apple"
  }
}
```

- `layer0` points to your PNG texture.  
- `parent: "item/generated"` is the simplest base model type.

---

## 6. Testing Your Pack

1. Open Minecraft 1.21.11.
2. Go to **Options → Resource Packs**.
3. Move your `MyFirstPack` folder (or ZIP it) into the resource packs folder if needed.
4. Enable the pack.
5. Spawn or hold an apple—you should see your 3D model.

---

## 7. Troubleshooting

- **Nothing shows up?** Check folder structure, filenames, and JSON syntax.  
- **Wrong texture?** Ensure `layer0` in the model matches the PNG name and location.  
- **Crashes?** Validate JSON (commas, brackets, quotes) and ensure all referenced files exist.

---

## 8. Next Steps

- Add more custom items or blocks.  
- Experiment with rotations, layers, and small animations.  
- Use overlays or advanced JSON once comfortable.  

This is the foundation of creating modern Minecraft resource packs.
