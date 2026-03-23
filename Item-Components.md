# Item Components

## Overview

Introduced  in 1.21.4, the item components system allows for items within a resource pack to have new visual and functional representations within Minecraft’s modern version. Each item within a resource pack can have its model defined as an item component with conditions for its appearance.

Item Components is part of the newer model definition system for items and is essential for any advanced item customization within resource packs.

## Purpose

The item components system exists to:

- Enable override systems for items\
- Improve the readibility of item models\
- Implement more complex item models\
- Allow for the modular definition of items within a resource pack

## Core Concepts

### Component-Based Structure

Items in newer versions of Minecraft resource packs are defined with components rather than long override systems.

### Conditions

Rendering can change if certain conditions are met such as:
- Item state (blocking, pulling, drawn)
- Data values (custom model data)

### Modularity
Components can be nested in each other allowing complex behavior all in one file

## Common Component Types

### Model
Defines base model used for the item

### Condition
applies logic to determine when a model or component is used

###range dispatch
Selects models based on numeric ranges (ex. cooldowns or custom model data)

### Select
Chooses between multiple options based on values

## Custom Model Data
Custom Model Data is a main use of Item Components
It allows resource packs to assign alternate models to items using integers or strings

Within item components system, Custom model data is gennerally  implemented by using:
- Range Dispatch
- Select
-# See custom model data for more


| Legacy System | Item Components |
|--------------|----------------|
| Flat override list | Nested component structure |
| Hard to maintain | Modular and readable |
| Limited flexibility | Highly flexible |
| Repetition-heavy | Reusable logic |


## Use Cases

- Custom weapons with multiple visual states
- Items that change appearance based on durability
- Complex tools with upgrade paths
- Pack-wide item systems using shared logic


## Packs Index
This page is the overview page for all Item Component related topics:

- Bundle Selected Item
- Composite
- Condition
- Empty 
- Model
- Range Dispatch
- Select
- Special 