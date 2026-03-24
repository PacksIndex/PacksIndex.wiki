# Parent Models (Minecraft Resource Packs)

## Overview
In Minecraft resource packs, a **parent model** is a JSON model that other item or block models inherit from using the `"parent"` field.
This system allows models to reuse existing geometry, textures, and rendering logic instead of redefining everything from scratch. Parents are often used in items with many states, such as clocks or compasses. 

A parent model acts as a base template, and child models extend or override parts of it.

## How Parent Models Work

In a model JSON file, the parent is defined like this:
> For the sake of example we will be using `minecraft:item/generated`

```json
{
  "parent": "minecraft:item/generated"
}
```

This tells Minecraft:
> “Use this existing model as the base, then apply my changes on top.”

The child model can then override or add:
- Textures
- Overrides
- Display settings
- Custom model data rules



## Why Parent Models Exist

Parent models are used to:
- Reduce duplication across files
- Standardize item rendering
- Provide default behaviors for items
- Enable layered model systems (especially for tools and custom items)



## Common Built-In Minecraft Parent Models

Minecraft provides several default parent models you can use directly:

### Item Parents

- `minecraft:item/generated`
  - Used for flat 2D items (like most inventory icons)
  - Automatically applies standard GUI display settings

- `minecraft:item/handheld`
  - Used for tools and weapons held in 3D (swords, pickaxes, etc.)
  - Rotates item properly in hand

- `minecraft:item/handheld_rod`
  - Used for fishing rods and similar items with angled hold behavior



### Block/Model Parents

- `minecraft:block/cube_all`
  - A cube using the same texture on all sides

- `minecraft:block/cube`
  - Full cube with separate textures per face

- `minecraft:block/cross`
  - Used for plants and thin crossed-plane blocks (flowers, grass)

- `minecraft:block/carpets`
  - Flat top surface block style



### Utility Parents

- `minecraft:item/handheld_rod`
- `minecraft:block/orientable`
  - Blocks that rotate based on placement direction

- `minecraft:block/template_*`
  - Internal templates used by Minecraft for consistent block behavior



## Parent + Child Relationship

A child model inherits from a parent like this:

```json
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "minecraft:item/diamond_sword"
  }
}
```

The parent provides:
- structure
- rendering rules
- default transforms

The child provides:
- textures
- overrides
- custom behavior



## Important Rules

- Only one `"parent"` can be defined per model
- Parent chains can stack (a parent can have a parent)
- Child models override only what they explicitly redefine
- Missing fields are inherited from the parent


## How This Connects to Custom Models

Parent models are the foundation for systems like:
- Custom Model Data
- Override-based item systems (legacy)
- Conditional rendering pipelines

Most advanced resource packs rely heavily on chaining parents to build modular item systems.



## Summary
A parent model in Minecraft is a reusable JSON base model that defines default structure and behavior. All custom models build on top of these parents to avoid duplication and maintain consistency across resource packs.

