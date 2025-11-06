**Note:** For the full structure of commands and `.jsons` in this version, see [1.21.8 Formatting](https://github.com/Nycto9648/PacksIndex/wiki/1.21.8-Formatting)

## 📘 Custom Model Data – Data Component Format

### `minecraft:custom_model_data`
- **Type:** `[NBT Compound / JSON Object]`  
- **Purpose:** Container of values used by item model definitions for **model selection** and **coloring**.
<br>

### `floats`
- **Type:** `[NBT List / JSON Array]` of `[Float]`  
- **Used for:** The **range_dispatch** model type (selects a model based on a range of floats).  
- **Behavior:** If no matching value is found, the **fallback model** is used.
<br>

### `flags`
- **Type:** `[Byte Array]` (list of booleans)  
- **Used for:** The **condition** model type (model selection based on boolean flags).
