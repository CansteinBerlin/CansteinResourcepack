# About

This is the server resourcepack for the minecraft server network Canstein-Berlin. In here are the self-made client contents for all players, especially for the church services.

This resource pack can be activated on the server in the latest official version with the season-specific command (e.g. `/ostersound`).

## Table of Contents

- [About](#about)
- [Canstein Java Resource Pack](#canstein-java-resource-pack)
  - [Supported Minecraft Versions](#supported-minecraft-versions)
  - [Features](#features-1)
  - [Custom Item Models](#custom-item-models)
  - [Textures and Visual Changes](#textures-and-visual-changes)
  - [Event Audio](#event-audio)
  - [Pack Structure](#pack-structure)
  - [Version-specific Overlay](#version-specific-overlay)
- [Canstein Bedrock Resource Pack](#canstein-bedrock-resource-pack)
  - [Features](#features)
  - [Supported Platforms](#supported-platforms)
  - [Installation](#installation)
  - [Geyser Integration](#geyser-integration)
  - [Custom Item Mappings](#custom-item-mappings)
  - [Textures and Sounds](#textures-and-sounds)

<br>

# Canstein Java Resource Pack

## Supported Minecraft Versions

### Declared resource-pack format range

The current `pack.mcmeta` declares the following compatibility range:

| Metadata field | Declared value |
|---|---:|
| `min_format` | `15.0` |
| `max_format` | `97.0` |
| `supported_formats` | `15`–`97` |
| Modern overlay | `75`–`97.1` |

The declared main-pack format range **15.0–97.0** corresponds to Minecraft Java **1.20–26.2**. Resource-pack format numbers describe the asset/resource-pack structure expected by Minecraft; they are not Minecraft game version numbers. Several Minecraft releases can share one format.

### Compatibility test status

| Minecraft Java version | Resource-pack format | Test status |
|---|---:|---|
| **26.3** | **97** | ✅ Tested successfully |
| **26.2** | **88** | ✅ Tested successfully |
| **26.1** | **84** |  Not checked yet |
| **1.21.11** | **75** | ✅ Tested successfully |
| **1.21.10** | **69** | ✅ Tested successfully |
| **1.21.7** | **64** | ✅ Tested successfully |
| **1.21.5** | **55** | ✅ Tested successfully |
| **1.21.4** | **46** | ✅ Tested successfully |
| **1.21.1** | **34** | ✅ Tested successfully |

### Minecraft versions covered by the declared format range

The format range in `pack.mcmeta` covers the following Java Edition release groups:

| Resource-pack format | Minecraft Java versions |
|---:|---|
| 15 | 1.20 – 1.20.1 |
| 18 | 1.20.2 |
| 22 | 1.20.3 – 1.20.4 |
| 32 | 1.20.5 – 1.20.6 |
| 34 | 1.21 – 1.21.1 |
| 42 | 1.21.2 – 1.21.3 |
| 46 | 1.21.4 |
| 55 | 1.21.5 |
| 63 | 1.21.6 |
| 64 | 1.21.7 – 1.21.8 |
| 69 | 1.21.9 – 1.21.10 |
| 75 | 1.21.11 |
| 84 | 26.1 |
| 88 | 26.2 |
| 97.1 | 26.3 |

The table describes Minecraft's resource-pack format mapping. Being inside the declared format range does not mean every listed game version has been individually tested. See the test-status table above for the versions that have actually been checked.

## Features

### Custom item models

The pack defines custom item models using Minecraft's item model definitions. Most custom models are selected through `minecraft:custom_model_data`; the normal vanilla model remains the fallback when no matching custom value is supplied.

| Base item | Custom Model Data | Custom model |
|---|---:|---|
| Apple | `1` | Ox-tongue powder |
| Apple | `2`–`9` | Apple stages 0–7 |
| Barrier | `3` | Check mark |
| Bucket | `1` | Empty wine bottle |
| Carrot | `1` | Celery |
| Carrot | `2` | Celery block |
| Cooked mutton | `1` | Cooked lamb gigot |
| Dandelion | `1` | Ox-tongue |
| Dandelion | `2` | Ox-tongue block |
| Diamond sword | `2` | Roemer spear |
| Diamond sword | `5` | Ninja sword 1 |
| Diamond sword | `6` | Ninja sword 2 |
| Iron sword | `1` | Epic sword |
| Milk bucket | `1` | Wine |
| Mutton | `1` | Lamb gigot |
| Paper | `1` | Crank |
| Sugar | `1` | Flour |
| Sweet berries | `1` | Grapes |
| Sweet berries | `2` | Grape block |
| Sweet berries | `3` | Empty grape block |
| Wooden hoe | `1` | Cannon |

The shield has a separate custom appearance for its normal and blocking/using states. The pitcher plant also has a custom item model.

**Important:** The resource pack supplies the client-side models and textures. To display custom items in-game, the server (or another system that creates the items) must provide the matching base item and `CustomModelData` value. The pack does not create or distribute those items by itself.

### Textures and visual changes

The pack includes custom or overridden textures for selected blocks, items, entities, and interface elements. Examples include:

- Animated or multi-stage textures, including apple stages and selected block textures.
- Custom item textures for grapes, wine, flour, celery, meat cuts, weapons, a crank, and other server-specific items.
- Selected block texture variations, including barrels, hoppers, ores/blocks, quartz, red sand, concrete, and stone.
- Custom elytra textures.
- A custom fern-related item/block appearance and naming for the pitcher plant.
- A custom Minecraft title-screen Mojang Studios texture.
- English and German language entries for the custom fern name.

### Event audio

The pack contains nine OGG audio files and defines the following sound event identifiers in the `event` namespace:

| Sound event | Audio asset |
|---|---|
| `event:bell` | `bell/bell-1.ogg` |
| `event:einstieg` | `einstieg/einstieg.ogg` |
| `event:oh-du-froehliche` | `oh-du-froehliche/oh-du-froehliche.ogg` |
| `event:praise` | `praise/praise.ogg` |
| `event:waymaker` | `waymaker/waymaker.ogg` |
| `event:zweifel` | `zweifel/zweifel.ogg` |
| `event:der-fels` | `halloween/der_fels.ogg` |
| `event:ocean` | `halloween/oceans.ogg` |
| `event:segne-dich` | `halloween/segne_dich.ogg` |

The audio files and sound-event definitions are included in the pack. Playing them in a particular situation requires the server, a datapack, a plugin, or another command/system to trigger the corresponding sound event.

## Pack structure

```text
resourcepack/
├── pack.mcmeta
├── pack.png
├── assets/
│   ├── event/
│   │   ├── sounds.json
│   │   └── sounds/
│   │       ├── bell/
│   │       ├── einstieg/
│   │       ├── halloween/
│   │       ├── oh-du-froehliche/
│   │       ├── praise/
│   │       ├── waymaker/
│   │       └── zweifel/
│   └── minecraft/
│       ├── atlases/
│       ├── equipment/
│       ├── items/
│       ├── lang/
│       ├── models/
│       └── textures/
└── modern/
    └── minecraft/
        ├── atlases/
        ├── items/
        ├── lang/
        ├── models/
        └── textures/
```

### Version-specific overlay

The root `assets/` directory contains the main resource-pack assets. The `modern/` directory is registered as a Minecraft resource-pack overlay in `pack.mcmeta` and contains modern asset definitions. Minecraft selects the overlay according to the format range declared in the metadata.

The supplied overlay entry is configured for formats `75` through `97.1`. Do not remove or rename the `modern/` directory or its overlay entry unless you are intentionally changing the pack's version compatibility.

# Canstein Bedrock Resource Pack

A Bedrock Edition port of the **Canstein Event Resource Pack**, originally developed for the Canstein-Berlin Minecraft Server Network.

The Bedrock version aims to bring the visual and audio experience of the original Java Edition resource pack to Minecraft Bedrock Edition, including custom textures, items, and event sounds.

## Features

The Bedrock Resource Pack includes:

- Custom item textures from the Java Edition resource pack.
- Custom item appearances for server-specific items.
- Custom event sounds and music from the Java Edition resource pack.
- Adapted textures and assets for Minecraft Bedrock Edition.
- Support for custom items provided through Geyser mappings.

**The goal is to provide as much of the original Java Edition resource pack experience as possible on Bedrock Edition.**

## Supported Platforms

- Minecraft Bedrock Edition
- Java Edition servers using Geyser
- Geyser-based cross-platform multiplayer environments

Compatibility with the new Bedrock Versions.

## Installation

### For Players

If the resource pack is distributed by the server:

1. Join the Canstein-Berlin server using Minecraft Bedrock Edition.
2. Accept the server's resource pack download prompt.
3. Wait until the resource pack has finished downloading.
4. Join the server and enjoy the custom textures and sounds.

If the pack is distributed separately:

1. Download the `.mcpack` file.
2. Open the file with Minecraft Bedrock Edition.
3. Minecraft will import the resource pack automatically.
4. Activate it under **Settings → Global Resources** or in the relevant world settings.

## Geyser Integration

**Important:** The Bedrock Resource Pack alone does not automatically translate Java Edition custom items into their Bedrock equivalents.

When playing on a Java server through Geyser, custom items may require additional Geyser mappings.

Geyser translates Java Edition items into Bedrock-compatible items. Custom item mappings tell Geyser which Bedrock item definition should be used for a particular Java custom item.

### Resource Pack Configuration

The Bedrock Resource Pack must be made available to Bedrock players.

Distribute it through Geyser's resource pack configuration.

## Custom Item Mappings

### Why are mappings necessary?

Java Edition and Bedrock Edition handle custom items differently.

Java custom items often use a vanilla base item combined with `CustomModelData` or other item components.

Bedrock Edition uses its own item definitions and identifiers.

Geyser needs mappings to connect these two systems.

For example:

A Java item using a specific base item and custom model data must be translated into the corresponding Bedrock custom item identifier.

The Bedrock resource pack then provides the appearance of that item.

### Where do the mappings go?

Geyser custom mappings are configured server-side.

They are **not placed inside the Bedrock resource pack**.

Depending on your Geyser version and configuration, custom mappings are defined in the Geyser custom mappings configuration, commonly `custom_mappings.json`.

The Mappings Files can be found in the Folder [./bedrock/custom_mappings/](bedrock/custom_mappings/)

Always use the mapping format supported by your installed Geyser version.

**Note:** This example illustrates the relationship between a custom item and its Bedrock identifier. It is not a guaranteed drop-in configuration for every Geyser version. Check the current Geyser documentation for the exact schema and supported mapping properties.

### Important Mapping Rules

- Every custom item must have a matching Bedrock item definition.
- The identifier in the mapping must match the identifier registered by the Bedrock resource pack.
- The Java item properties must match the actual items generated by your server.
- Custom item definitions must be available to Bedrock clients.
- Missing or incorrect mappings may cause items to appear as vanilla items or otherwise display incorrectly.

## Textures and Sounds

The Bedrock Resource Pack aims to include the textures and sounds from the original Java Edition resource pack.

### Textures

The original Java textures have been adapted for Bedrock Edition where necessary.

This includes custom item textures, block textures, and other visual assets.

Some assets may require a different implementation because Java and Bedrock use different resource pack formats and rendering systems.

> [!NOTE]
> Not every Java Texture is adapted to bedrock, but a lot

### Sounds

The custom event sounds from the Java Edition pack are also included in the Bedrock version.

The audio files are adapted for Bedrock's sound system.

**Important:** Including a sound in the resource pack does not automatically play it. The server must trigger the corresponding sound through a compatible command, plugin, or other supported mechanism. The mechanism to trigger them is the same as in the Java edition.
