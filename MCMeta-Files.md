pack.mcmeta — Formal Specification and Historical Reference
Overview

pack.mcmeta is the root metadata definition file for all Minecraft resource packs and data packs.
It functions as the entry point, compatibility gate, and version router for the entire pack.

Minecraft evaluates pack.mcmeta before any assets, data, models, textures, or language files are read.
If this file is missing, invalid, or incompatible, the pack is rejected outright.

Historical Context

The pack.mcmeta file was introduced alongside the resource pack system in Minecraft 1.6 as a replacement for the older texture pack format. Its purpose was to:

Provide forward-compatibility signaling

Prevent silent corruption across versions

Enable controlled evolution of asset schemas

Over time, pack.mcmeta evolved from a simple version marker into a multi-version dispatch system supporting overlays, localization, and structured text.

Mandatory File Characteristics

The following rules are absolute:

File name must be exactly pack.mcmeta

Must exist in the root directory of the pack

Must be valid JSON

Must be encoded in UTF-8

Must contain a top-level pack object

Must define pack.pack_format

Violation of any rule causes the pack to be ignored or disabled.

Load Order and Validation

Minecraft processes packs in this order:

Detect pack directory

Parse pack.mcmeta

Validate JSON structure

Validate pack_format

Resolve overlays

Load assets and data

Failure at steps 2–4 aborts loading entirely.

Top-Level JSON Structure

Valid root-level objects include:

pack
Required. Core metadata and compatibility.

language
Optional. Declares available language files.

overlays
Optional. Enables multi-version asset routing.

No other root keys are recognized.

The pack Object

The pack object is mandatory and defines the pack’s identity and compatibility.

Structure
```json
"pack": {
  "pack_format": 26,
  "description": "Example Pack"
}
```

Required Fields

pack_format

description

pack_format — Compatibility Schema

pack_format is an integer representing the internal asset schema version, not the game version.

It controls:

Whether the pack loads

Whether warnings are shown

Which asset rules apply

Whether overlays activate

Behavior Rules

Lower than expected
Pack loads with a warning

Higher than expected
Pack is disabled

Exact match
Pack loads normally

Resource Pack pack_format Reference

This table applies to resource packs only.

| Minecraft Version(s)              | pack_format |
|----------------------------------|------------|
| 1.6.1 – 1.8.9                     | 1          |
| 1.9 – 1.10.2                      | 2          |
| 1.11 – 1.12.2                     | 3          |
| 1.13 – 1.14.4                     | 4          |
| 1.15 – 1.16.1                     | 5          |
| 1.16.2 – 1.16.5                   | 6          |
| 1.17 – 1.17.1                     | 7          |
| 1.18 – 1.18.2                     | 8          |
| 1.19 – 1.19.2                     | 9          |
| 1.19.3                            | 12         |
| 1.19.4                            | 13         |
| 1.20 – 1.20.1                     | 15         |
| 1.20.2                            | 18         |
| 1.20.3 – 1.20.4                   | 22         |
| 1.20.5                            | 32         |
| 1.21.4                            | 46         |
| 1.21.5                            | 55         |
| 1.21.6                            | 63         |
| 1.21.7                            | 64         |
| 1.21.8                            | 64         |
| 1.21.9                            | 69         |
| 1.21.10                            | 69         |

These values are subject to change without notice.

description — Pack Display Metadata

The description field controls how the pack appears in the Resource Pack menu.

Supported Formats

Plain string

Formatting-code string

JSON text component array

Plain String Example
"description": "Void Casino Resource Pack"

JSON Text Component Example
"description": [
  { "text": "Void Casino\n", "color": "dark_purple", "bold": true },
  { "text": "Forged in shadow, honored in stone.", "italic": true }
]


JSON descriptions support:

Colors

Line breaks

Bold and italic formatting

Events such as hover and click

The language Object

Introduced in 1.13, the language object declares language definitions bundled with the pack.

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
Required. Display name in the language menu.

region
Optional. Region descriptor.

bidirectional
Optional. Enables right-to-left text rendering.

Language File Resolution

Language definitions correspond to files located at:

assets/<namespace>/lang/<language_code>.json


Example:

assets/minecraft/lang/en_us.json


Declared languages without corresponding files are ignored.

The overlays Object

Introduced in Minecraft 1.20, overlays allow a single pack to support multiple pack_format values.

This system exists to prevent duplication and enable clean version separation.

Overlay Structure
```json
"overlays": {
  "entries": [
    {
      "formats": [15],
      "directory": "overlays/1_20"
    },
    {
      "formats": [18, 22, 26],
      "directory": "overlays/modern"
    }
  ]
}
```
Fields

formats
List of pack_format values this overlay applies to.

directory
Folder containing override assets.

Overlay Resolution Rules

The base pack always loads first

Matching overlays load afterward

Overlay assets override base assets

Multiple overlays may apply if formats overlap

Overlays do not replace pack.mcmeta

Overlay Directory Layout

Overlay folders mirror standard pack structure.

Example:

overlays/
  modern/
    assets/
      minecraft/

pack.mcmeta in Data Packs

Data packs also require pack.mcmeta, but use different pack_format values.

Example Data Pack Definition
```json
{
  "pack": {
    "pack_format": 26,
    "description": "Void Casino Datapack"
  }
}
```

Resource pack and data pack pack_format values are not interchangeable.

Error Conditions and Failure Modes

Common reasons packs fail to load:

Invalid JSON syntax

Trailing commas

Smart quotes

Incorrect encoding

Incorrect pack_format

File named incorrectly

pack.mcmeta placed in subdirectory

Unsupported root keys

Minecraft may fail silently or display a generic error.

Advanced and Professional Use Cases

Multi-version resource packs

Server-side enforced language packs

Modular branding packs

Long-term pack maintenance

Cross-version model compatibility

Overlay-driven schema migrations

Best Practices

Treat pack.mcmeta as infrastructure

Use overlays instead of duplicate packs

Match pack_format exactly when possible

Validate JSON before testing

Document pack_format changes internally

Summary

pack.mcmeta is:

The validation gate

The compatibility contract

The version router

The root authority

If this file is wrong, nothing else matters.