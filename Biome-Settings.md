# Biome Settings

Railways Untold lets you customize block types, track materials, structure targeting, and more on a per-biome basis using data packs. This means you can have sandstone tunnels in deserts, mossy cobblestone pillars in jungles, and oak tracks in forests — all without touching any config files.

## How It Works

We have a built-in data pack that contains a `defaults.json` which defines the global defaults for all settings. You can override this by creating your own `defaults.json` or any subset of these settings for specific biomes by adding your own JSON files to a data pack.

When the mod needs a setting (e.g., which block to use for a tunnel wall), it:

1. Finds all biome settings entries that match the current biome
2. Sorts them by **priority** (highest first), then by **specificity** (direct biome IDs beat tags)
3. For each setting, uses the first value it finds
4. Falls back to the built-in defaults for anything not overridden

## File Location

If you are not yet familiar with datapacks I strongly suggest doing your own research online to understand how these work. This wiki will not have a tutorial on data packs in general so we assume you already know how they work.

Place your biome settings JSON files at:

```
data/<namespace>/railwaysuntold/biome_settings/<name>.json
```

For example, in a data pack called `my_pack`:

```
my_pack/
  pack.mcmeta
  data/
    my_pack/
      railwaysuntold/
        biome_settings/
          desert_theme.json
          ocean_theme.json
```

## JSON Format

All fields except `biome_filter` are optional. Only include the settings you want to override.

```json
{
  "biome_filter": [],
  "priority": 10,
  "tunnel_facade_block": "minecraft:stone_bricks",
  "support_pillar_block": "minecraft:deepslate_bricks",
  "terrain_fill_block": "minecraft:gravel",
  "terrain_fill_base_block": "minecraft:cobblestone",
  "station_foundation_block": "minecraft:cobblestone",
  "lighting_block": "minecraft:wall_torch",
  "lighting_attachment": 1,
  "track_material": "andesite",
  "track_gauge": "standard",
  "structure_target_tags": ["minecraft:village"],
  "structure_avoidance_blacklist": ["wythers:"],
  "structure_underground_list": ["minecraft:buried_treasures"]
}
```

### Field Reference

| Field | Type | Description |
|---|---|---|
| `biome_filter` | string array | Which biomes this entry applies to. Use biome IDs (`"minecraft:desert"`) or biome tags with a `#` prefix (`"#minecraft:is_forest"`). An empty array `[]` matches **all** biomes. |
| `priority` | integer | Higher priority entries override lower ones. Default: `10`. The built-in defaults use priority `0`. |
| `tunnel_facade_block` | string | Block used for tunnel walls. |
| `support_pillar_block` | string | Block used for support pillars under elevated tracks. This is currently not used often since the addition of bridges, and will ventually be removed completely |
| `terrain_fill_block` | string | Block used for the top two layers of terrain fill under low tracks. |
| `terrain_fill_base_block` | string | Block used for terrain fill below the top two layers. |
| `station_foundation_block` | string | Block used for station foundations when placed above air. |
| `lighting_block` | string | Block used for tunnel lighting. Supports block state properties in brackets (for lit Redstone Lamp etc). |
| `lighting_attachment` | integer | How lighting attaches: `1` = wall hanging (like a torch), `2` = embedded in wall (like glowstone). |
| `track_material` | string | Track material name. Values: `andesite`, `oak`, `birch`, `spruce`, `dark_oak`, `jungle`, `acacia`, `crimson`, `warped`, `blackstone`, `mangrove`, `cherry`, `bamboo`, `stripped_bamboo`, `ender`, `tieless`, `phantom`, `monorail`. This requires Steam 'n' Rails. |
| `structure_target_tags` | string array | Structure tags to target for station placement (e.g., `["minecraft:village"]`). |
| `structure_avoidance_blacklist` | string array | Structures to ignore during avoidance. Supports namespace prefixes (e.g., `"wythers:"` ignores all from that mod). |
| `structure_underground_list` | string array | Underground/underwater structures to skip during avoidance. |

### Block State Properties

Block IDs support bracket syntax for specifying block state properties:

```
"minecraft:mushroom_stem[up=false,down=false]"
"minecraft:campfire[lit=true]"
"minecraft:oak_log[axis=y]"
```

## Examples

### Desert Theme

Sandstone tunnels and sand fill in desert biomes:

`data/my_pack/railwaysuntold/biome_settings/desert_theme.json`
```json
{
  "biome_filter": ["minecraft:desert"],
  "priority": 10,
  "tunnel_facade_block": "minecraft:cut_sandstone",
  "support_pillar_block": "minecraft:sandstone_wall",
  "terrain_fill_block": "minecraft:sand",
  "terrain_fill_base_block": "minecraft:sandstone",
  "station_foundation_block": "minecraft:cut_sandstone",
  "lighting_block": "minecraft:soul_wall_torch"
}
```

### Forest Theme (Using Biome Tags)

Mossy stone for all forest biomes at once:

`data/my_pack/railwaysuntold/biome_settings/forest_theme.json`
```json
{
  "biome_filter": ["#minecraft:is_forest"],
  "priority": 10,
  "tunnel_facade_block": "minecraft:mossy_stone_bricks",
  "support_pillar_block": "minecraft:mossy_cobblestone_wall",
  "terrain_fill_block": "minecraft:coarse_dirt",
  "terrain_fill_base_block": "minecraft:mossy_cobblestone"
}
```

### Dark Forest Override

A more specific override for dark forests that builds on the forest theme. Because it uses a direct biome ID, it automatically wins over the tag-based forest theme at the same priority:

`data/my_pack/railwaysuntold/biome_settings/dark_forest.json`
```json
{
  "biome_filter": ["minecraft:dark_forest"],
  "priority": 10,
  "tunnel_facade_block": "minecraft:dark_oak_planks",
  "support_pillar_block": "minecraft:dark_oak_fence",
  "lighting_block": "minecraft:redstone_lamp[lit=true]",
  "lighting_attachment": 2
}
```

Since only `tunnel_facade_block`, `support_pillar_block`, `lighting_block`, and `lighting_attachment` are specified, the remaining settings (like `terrain_fill_block`) fall through to the forest theme (which matches via `#minecraft:is_forest`), and anything not in the forest theme falls through to the built-in defaults.

### Nether Theme

Crimson tracks and blackstone tunnels for nether biomes:

`data/my_pack/railwaysuntold/biome_settings/nether_theme.json`
```json
{
  "biome_filter": ["#minecraft:is_nether"],
  "priority": 10,
  "tunnel_facade_block": "minecraft:polished_blackstone_bricks",
  "support_pillar_block": "minecraft:polished_blackstone_wall",
  "terrain_fill_block": "minecraft:soul_sand",
  "terrain_fill_base_block": "minecraft:blackstone",
  "lighting_block": "minecraft:soul_wall_torch",
  "track_material": "crimson"
}
```

> **Note:** Non-default track materials require the [Steam 'n' Rails](https://modrinth.com/mod/create-steam-n-rails) mod.

### Changing the Global Defaults

To change the defaults for all biomes without targeting a specific one, use an empty `biome_filter` with a priority higher than `0` (the built-in default's priority):

`data/my_pack/railwaysuntold/biome_settings/my_defaults.json`
```json
{
  "biome_filter": [],
  "priority": 1,
  "tunnel_facade_block": "minecraft:stone_bricks",
  "support_pillar_block": "minecraft:stone_brick_wall",
  "lighting_block": "minecraft:lantern"
}
```

This overrides the built-in defaults globally, while still allowing biome-specific entries (at priority 10+) to take precedence.

### Disabling Structure Targeting

To disable station placement at villages (tracks will just go straight without seeking out structures):

`data/my_pack/railwaysuntold/biome_settings/no_villages.json`
```json
{
  "biome_filter": [],
  "priority": 1,
  "structure_target_tags": []
}
```

### Adding Modded Structure Avoidance

To make tracks ignore structures from a specific mod:

`data/my_pack/railwaysuntold/biome_settings/ignore_mod_structures.json`
```json
{
  "biome_filter": [],
  "priority": 1,
  "structure_avoidance_blacklist": ["wythers:", "supplementaries:"]
}
```

The trailing colon means "all structures from this namespace."

## Priority and Specificity

When multiple entries match the same biome, the resolution order is:

1. **Priority** (higher number wins)
2. **Specificity** at the same priority (direct biome IDs beat biome tags)
3. **Cascading** — for each individual setting, the first non-empty value from the sorted list is used

This means you can layer overrides naturally:

| Entry | Priority | Filter | Effect |
|---|---|---|---|
| Built-in defaults | 0 | `[]` (all biomes) | Base fallback for everything |
| Your global defaults | 1 | `[]` (all biomes) | Override specific global values |
| Forest theme | 10 | `#minecraft:is_forest` | Override for all forests |
| Dark forest theme | 10 | `minecraft:dark_forest` | More specific — wins over tag at same priority |

## Reloading

Biome settings are loaded as part of Minecraft's data pack system. Changes take effect:

- When starting/loading a world
- After running the `/reload` command

No server restart is required.

## Built-In Defaults

For reference, these are the built-in default values that ship with the mod:

```json
{
  "biome_filter": [],
  "priority": 0,
  "tunnel_facade_block": "create:small_scorchia_bricks",
  "support_pillar_block": "create:cut_deepslate_bricks",
  "terrain_fill_block": "minecraft:gravel",
  "terrain_fill_base_block": "minecraft:cobblestone",
  "station_foundation_block": "minecraft:cobblestone",
  "lighting_block": "minecraft:wall_torch",
  "lighting_attachment": 1,
  "track_material": "andesite",
  "track_gauge": "standard",
  "structure_target_tags": ["minecraft:village"],
  "structure_avoidance_blacklist": ["wythers:"],
  "structure_underground_list": [
    "minecraft:buried_treasures",
    "minecraft:mineshafts",
    "minecraft:ancient_cities",
    "minecraft:strongholds",
    "minecraft:trial_chambers",
    "minecraft:ocean_ruins",
    "minecraft:ocean_monuments",
    "minecraft:shipwrecks",
    "minecraft:ruined_portals",
    "terralith:underground",
    "terralith:underground_dungeon"
  ]
}
```

To override any of these, create your own biome settings file with a priority of `1` or higher.
