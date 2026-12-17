# About

This is the server resourcepack for the minecraft server network Canstein-Berlin. In here are the self-made client contents for all players, especially for the church services.

This resource pack can be activated on the server in the latest official version with the season-specific command (e.g. `/ostersound`).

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