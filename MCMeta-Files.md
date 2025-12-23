pack.mcmeta — Complete Technical Overview (1.6 → 1.21.10+)

The pack.mcmeta file is the mandatory metadata root for all resource packs and data packs in Minecraft.
If this file is missing, malformed, or incompatible, the pack will not load, regardless of how correct the rest of the files are.

Purpose of pack.mcmeta

Declares a folder as a valid Minecraft pack

Defines version compatibility

Controls pack description formatting

Enables language definitions

Enables multi-version overlays

Acts as the pack schema version gate

Minecraft reads pack.mcmeta before loading any assets.

File Rules (Non-Negotiable)

File name must be exactly pack.mcmeta

Must be located in the root of the pack

Must be valid JSON

Must be encoded in UTF-8

Must contain a pack object

Must contain pack.pack_format

One error means the pack is ignored or disabled.

Basic Structure
{
  "pack": {
    "pack_format": 15,
    "description": "My Resource Pack"
  }
}


This is the minimum valid file.

Root-Level Objects

pack
Required. Core metadata.

language
Optional. Custom language definitions.

overlays
Optional. Multi-version asset routing.

The pack Object

This object is mandatory.

Fields

pack_format
Required. Compatibility schema version.

description
Required. Displayed in the resource pack menu.

pack_format

pack_format determines which Minecraft versions can load the pack.

Too low: loads with a warning

Too high: pack is disabled

Exact match: no warning

pack_format does not equal the Minecraft version number.

Resource Pack pack_format Timeline

Minecraft 1.6 – 1.8: 1

Minecraft 1.9 – 1.10: 2

Minecraft 1.11 – 1.12: 3

Minecraft 1.13 – 1.14: 4

Minecraft 1.15 – 1.16.1: 5

Minecraft 1.16.2 – 1.16.5: 6

Minecraft 1.17 – 1.17.1: 7

Minecraft 1.18 – 1.18.2: 8

Minecraft 1.19 – 1.19.2: 9

Minecraft 1.19.3: 12

Minecraft 1.19.4: 13

Minecraft 1.20 – 1.20.1: 15

Minecraft 1.20.2: 18

Minecraft 1.20.3 – 1.20.4: 22

Minecraft 1.21 – 1.21.10: 26+ (subject to change)

Mojang may increment this without major visual changes.

description

Displayed in the Resource Pack UI.

Supported formats:

Plain strings

Formatting codes (section symbol formatting)

JSON text components

Plain Text Example
"description": "Void Casino Resource Pack"

JSON Text Component Example
"description": [
  { "text": "Void Casino\n", "color": "dark_purple", "bold": true },
  { "text": "Forged in shadow.", "italic": true }
]


JSON descriptions allow colors, line breaks, formatting, and hover events.

The language Object (1.13+)

Defines custom language entries.

Structure
"language": {
  "en_us": {
    "name": "English (Void)",
    "region": "Umbra",
    "bidirectional": false
  }
}

Fields

name
Required. Language display name.

region
Optional. Region label.

bidirectional
Optional. Enables right-to-left rendering.

Language File Location
assets/<namespace>/lang/<language_code>.json


Example:

assets/minecraft/lang/en_us.json

The overlays Object (1.20+)

Allows multiple pack_format values in a single pack.

Used to:

Support multiple Minecraft versions

Avoid duplicated packs

Version-gate breaking changes

Overlay Structure
"overlays": {
  "entries": [
    {
      "formats": [15],
      "directory": "overlays/1_20"
    },
    {
      "formats": [18, 22],
      "directory": "overlays/1_20_2_plus"
    }
  ]
}

How Overlays Work

Minecraft checks the current pack_format

If it matches an entry in formats

Assets are loaded from the specified directory

Overlay assets override base assets

Overlay folders mirror the normal pack structure.

Overlay Folder Example
overlays/
  1_20/
    assets/
      minecraft/

Data Packs and pack.mcmeta

Data packs also require pack.mcmeta.

Data Pack Example
{
  "pack": {
    "pack_format": 26,
    "description": "Void Casino Datapack"
  }
}


Data pack pack_format values are separate from resource packs and are versioned independently.

Common Failure Causes

Trailing commas

Smart quotes

Incorrect file encoding

Incorrect pack_format

File named pack.mcmeta.txt

pack.mcmeta not in the root directory

Invalid JSON arrays or objects

Minecraft may silently reject the pack.

Advanced Usage

Version-gated textures

Multi-version model systems

Language injection for servers

Modular packs for mod loaders

Dynamic branding via JSON descriptions

Best Practices

Use overlays instead of duplicate packs

Match pack_format exactly when possible

Use JSON descriptions for flexibility

Validate JSON before testing

Treat pack.mcmeta as infrastructure, not decoration

Summary

pack.mcmeta is:

The entry point

The compatibility gate

The version router

The reason your pack loads

Everything else is optional.
This file is not.