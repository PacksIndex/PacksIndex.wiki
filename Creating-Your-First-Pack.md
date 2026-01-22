# How to Make Your First Resource Pack (Minecraft 1.21.11)

This guide will take you from **zero to your first working 3D model** in Minecraft.  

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

1. Open your model in **Blockbench**.
2. Go to **File → Export → Export Java Model**.
3. Save the model JSON into `assets/minecraft/models/item/`.
4. Save the corresponding PNG texture into `assets/minecraft/textures/item/`.

> Make sure the texture filename matches what your model JSON references.

---

## 5. Linking the Model to Minecraft

When you export your model from Blockbench, it already knows which texture to use. The **only thing you need to do** is make sure the PNG texture is saved in:

```
assets/minecraft/textures/item/
```

- The model JSON will automatically reference this texture.  
- No manual editing of the JSON is required at this stage.


---

## 6. Testing Your Pack

1. Open Minecraft 
2. Go to **Options → Resource Packs**.
3. Move your resource pack folder (or ZIP it) into the resource packs folder if needed.
4. Enable the pack.
5. Spawn or hold the item associated with your model—you should see your model appear.

---

## 7. Troubleshooting

- **Model does not appear?** Check folder structure, filenames, and JSON syntax. To ensure your JSON has no syntax errors, paste it into an online parser such as [this](https://jsonformatter.curiousconcept.com/#) or [thi](https://jsonchecker.com) to validate it.
- **Texture is wrong or missing?** Make sure the PNG name matches the `layer0` reference in the model JSON.  
- **Pack not appearing?** Make sure your mcmeta is correct, and that you are on 1.21.4+

---

## 8. Next Steps

- Add more custom items or blocks.  
- Experiment with rotations, layers, and simple animations.  
- Use overlays or advanced JSON features once comfortable.  

This is the foundation of creating modern Minecraft resource packs.
