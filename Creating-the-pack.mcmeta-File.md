# Creating the `pack.mcmeta` File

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
<br>

[**Proceed to Folder Structure →**](https://github.com/PacksIndex/PacksIndex/wiki/Folder-Structure) <br>
[**← Preparing Your Workspace**](https://github.com/PacksIndex/PacksIndex/wiki/Preparing-Your-Workspace)