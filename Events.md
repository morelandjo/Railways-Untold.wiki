# Events

Railways Untold supports custom events — schematic structures that are placed randomly along generated tracks. Events are defined via data packs, allowing you to add your own structures, control how often they appear, and restrict them to specific biomes.

## How It Works

The mod loads event definitions from data packs at startup and on `/reload`. During track generation, when the event system triggers (based on chance and distance settings in the config), it:

1. Collects all loaded event definitions
2. Filters by the **biome** at the current track position (whitelist/blacklist)
3. Selects one event using **weighted random** selection
4. Validates the terrain (ground level must be within 5 blocks of track height)
5. Places the schematic, connecting it inline with the track

## Config Settings

These settings remain in `config/railways-untold/config.toml` and act as global controls:

| Setting | Default | Range | Description |
|---|---|---|---|
| `customEvents` | `false` | boolean | Master toggle for the event system. Must be `true` for any events to place. |
| `eventChance` | `15` | 1-100 | Percentage chance per eligible position to attempt event placement. |
| `eventSeparationMinDistance` | `500` | 100-5000 | Minimum blocks between consecutive events. |

## File Location

Place your event definition JSON files at:

```
data/<namespace>/railwaysuntold/events/<name>.json
```

Place the corresponding `.nbt` schematic files at:

```
data/<namespace>/structure/<path>.nbt
```

For example, in a data pack called `my_events`:

```
my_events/
  pack.mcmeta
  data/
    my_events/
      railwaysuntold/
        events/
          abandoned_minecart.json
          broken_bridge.json
      structure/
        events/
          abandoned_minecart.nbt
          broken_bridge.nbt
```

## JSON Format

```json
{
  "schematic": "my_events:events/abandoned_minecart",
  "weight": 10,
  "biome_whitelist": [],
  "biome_blacklist": []
}
```

### Field Reference

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `schematic` | string | **Yes** | — | Resource location of the `.nbt` schematic. Resolves to `data/<namespace>/structure/<path>.nbt`. For example, `"my_events:events/abandoned_minecart"` loads `data/my_events/structure/events/abandoned_minecart.nbt`. |
| `weight` | integer | No | `10` | Relative weight for random selection. Higher values mean the event is chosen more often compared to other events. |
| `biome_whitelist` | string array | No | `[]` | If non-empty, the event can **only** appear in these biomes. Supports biome IDs (`"minecraft:plains"`) and biome tags (`"#minecraft:is_forest"`). An empty array means all biomes are allowed. |
| `biome_blacklist` | string array | No | `[]` | The event will **never** appear in these biomes. Applied after the whitelist. Same syntax as whitelist. |

## Schematic Requirements

Event schematics must meet these validation requirements:

- **Edge-to-edge track**, **dead-end track**, or **start track**: The schematic must contain Create track blocks on two opposite edges (entry and exit), OR track blocks on one edge and a Dead End or Start marker block on the opposite edge
- **Flat track**: All track, dead end, and start blocks must be at the same Y level within the schematic
- **Straight alignment**: Track must run in a straight line from one edge to the opposite edge

The mod automatically detects the track direction (North/South or East/West) and rotates the schematic to align with the current track expansion direction.

### Dead-End Events

A schematic can use the `railwaysuntold:dead_end` marker block on one edge instead of a track block. This creates a **dead-end event** — when placed, track connects from the entry edge to the dead end position, and the expansion head is terminated (no further track is generated from that head).

The Dead End block is a marker only. It is not placed in the world — it is skipped during schematic placement, just like `structure_void`. It exists so that schematic builders can visually mark where the track should terminate.

To create a dead-end schematic:
1. Place Create track block(s) on one edge of your structure
2. Place the Dead End block on the opposite edge, at the same Y level and same perpendicular offset as the track
3. Build your structure around/between them
4. Save as `.nbt`

### Start Events

A schematic can use the `railwaysuntold:start` marker block on one edge instead of a track block. This creates a **start event** — when placed, track connects from the entry edge to the start position, the current expansion head is terminated, and a **new expansion head** is spawned at the start block's position.

The Start block is **directional** — it has a facing direction (shown by a black arrow on top). The new head will expand in whichever direction the arrow points. Place the block facing the direction you want the new track to generate.

The Start block is a marker only. It is not placed in the world — it is replaced with track during schematic placement.

To create a start schematic:
1. Place Create track block(s) on one edge of your structure
2. Place the Start block on the opposite edge, at the same Y level and same perpendicular offset as the track
3. Rotate the Start block so the arrow points in the desired new head direction
4. Build your structure around/between them
5. Save as `.nbt`

### Creating Event Schematics

1. Build your event structure in-game with Create tracks running through it edge-to-edge (or edge-to-dead-end, or edge-to-start)
2. Use a schematic tool (like Create's Schematic and Quill) to save the structure as a `.nbt` file
3. Place the `.nbt` file in your data pack's `structure/` directory

## Examples

### Abandoned Minecart Scene

A simple abandoned minecart event that appears in any biome except oceans:

`data/my_events/railwaysuntold/events/abandoned_minecart.json`
```json
{
  "schematic": "my_events:events/abandoned_minecart",
  "weight": 20,
  "biome_whitelist": [],
  "biome_blacklist": ["#minecraft:is_ocean"]
}
```

### Rare Nether Crossing

A rare event that only appears in nether biomes:

`data/my_events/railwaysuntold/events/nether_crossing.json`
```json
{
  "schematic": "my_events:events/nether_crossing",
  "weight": 5,
  "biome_whitelist": ["#minecraft:is_nether"],
  "biome_blacklist": []
}
```

### Common vs Rare Events

Weight controls relative frequency. With these two events, the common one appears roughly 4x as often:

```json
{ "schematic": "my_events:events/signal_post", "weight": 40 }
```
```json
{ "schematic": "my_events:events/collapsed_tunnel", "weight": 10 }
```

## Weighted Selection

When multiple events are eligible (after biome filtering), one is selected using weighted random:

- Sum all eligible event weights
- Roll a random number in `[0, total)`
- The event whose weight range contains the roll is selected

For example, with three events of weight 10, 20, and 10 (total 40):
- Event A: 25% chance (10/40)
- Event B: 50% chance (20/40)
- Event C: 25% chance (10/40)

## Placement Guards

Even after an event is selected, placement can still be rejected by these guards:

1. **Minimum distance** — Must be at least `eventSeparationMinDistance` blocks since the last event
2. **Village proximity** — Must be at least 300 blocks from any targeted village center
3. **Branch proximity** — Must be at least 50 blocks since the last branch placement
4. **Ground level** — Terrain at the start, middle, and end of the event footprint must be within 5 blocks of track height

## Reloading

Event definitions are loaded as part of Minecraft's data pack system. Changes take effect:

- When starting/loading a world
- After running the `/reload` command

No server restart is required.