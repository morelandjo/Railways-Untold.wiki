# Trains

Railways Untold places a starting train on the generated track when a world is first loaded. The train design is defined via a data pack, allowing you to replace the default train with your own custom Create train schematic.

## How It Works

The mod loads train definitions from data packs at startup and on `/reload`. When the starting train needs to be placed, the mod uses the active train definition's schematic. Only one train definition is active at a time — if multiple are defined, the first one alphabetically (by `namespace:path`) is used.

## Config Settings

This setting remains in `config/railways-untold/config.toml`:

| Setting | Default | Description |
|---|---|---|
| `startingTrain` | `true` | Whether to place a train at the starting track position when the world is first generated. |

## File Location

Place your train definition JSON file at:

```
data/<namespace>/railwaysuntold/trains/<name>.json
```

Place the corresponding `.nbt` schematic file at:

```
data/<namespace>/structure/<path>.nbt
```

For example, in a data pack called `my_train`:

```
my_train/
  pack.mcmeta
  data/
    my_train/
      railwaysuntold/
        trains/
          custom_train.json
      structure/
        trains/
          custom_train.nbt
```

## JSON Format

```json
{
  "schematic": "my_train:trains/custom_train",
  "front_facing": "auto"
}
```

### Field Reference

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `schematic` | string | **Yes** | — | Resource location of the `.nbt` schematic. Resolves to `data/<namespace>/structure/<path>.nbt`. For example, `"my_train:trains/custom_train"` loads `data/my_train/structure/trains/custom_train.nbt`. |
| `front_facing` | string | No | `"auto"` | Which direction the front of the train faces in the schematic. See Front Facing Detection below. |

### Front Facing Values

| Value | Description |
|---|---|
| `auto` | Auto-detect using smokestack blocks, then steam whistle blocks, then control seats. |
| `north` | The front of the train faces north in the schematic. |
| `south` | The front of the train faces south in the schematic. |
| `east` | The front of the train faces east in the schematic. |
| `west` | The front of the train faces west in the schematic. |

## Schematic Requirements

Train schematics must be saved as **assembled Create trains** (not loose blocks):

1. **Build and assemble** your train in-game using Create's train assembly system
2. The train must have at least one **carriage contraption** with bogeys
3. Use a schematic tool (like Create's Schematic and Quill) to save the assembled train

The schematic is validated on load. The mod checks for:
- Valid `carriage_contraption` entities in the NBT data
- Proper bogey layout and spacing
- Assembly direction detection

If validation fails, the mod falls back to the built-in default train and logs a warning.

### Multi-Carriage Trains

Multi-carriage trains are supported. The mod detects carriage boundaries by analyzing bogey positions and entity fingerprints, then calculates inter-carriage spacing for proper assembly on the track.

### Front Facing Detection

When `front_facing` is set to `"auto"`, the mod detects the front of the train by searching for these blocks in order:

1. **Smokestack blocks** — blocks with "smokestack" in the name
2. **Steam whistle blocks** — blocks with "steam_whistle" in the name
3. **Control seats** — the `FrontControls` flag on carriage contraptions

If auto-detection produces the wrong result, use an explicit direction value.

## Built-In Default

The mod ships with a built-in default train definition:

`data/railwaysuntold/railwaysuntold/trains/default_train.json`
```json
{
  "schematic": "railwaysuntold:train",
  "front_facing": "auto"
}
```

This uses the bundled `train.nbt` schematic. To replace it, create a data pack with your own train definition. Since only one train is active (first alphabetically), you can either:

- **Override** the default by using the same path: `data/railwaysuntold/railwaysuntold/trains/default_train.json`
- **Add** your own with a namespace that sorts before `railwaysuntold` (e.g., `aaa_my_pack`)

## Examples

### Custom Steam Locomotive

Replace the default train with your own steam locomotive:

`data/my_train/railwaysuntold/trains/steam_locomotive.json`
```json
{
  "schematic": "my_train:trains/steam_locomotive",
  "front_facing": "auto"
}
```

### Train with Explicit Facing

If auto-detection gets the front wrong (e.g., the train has no smokestack):

`data/my_train/railwaysuntold/trains/diesel_engine.json`
```json
{
  "schematic": "my_train:trains/diesel_engine",
  "front_facing": "north"
}
```

### Overriding the Default

To replace the built-in train without worrying about alphabetical sorting:

`data/my_train/railwaysuntold/trains/default_train.json`
```json
{
  "schematic": "my_train:trains/my_custom_train",
  "front_facing": "auto"
}
```

Using the exact same path (`railwaysuntold/trains/default_train.json`) with a different namespace causes Minecraft's data pack system to merge them, with the higher-priority data pack winning.

## Which Train Is Active?

If multiple train definitions exist across data packs, the mod selects one deterministically:

1. All valid train JSONs are collected from all data packs
2. They are sorted alphabetically by their full resource location (`namespace:path`)
3. Each is loaded and validated in order
4. The **first valid** definition becomes the active train

To ensure your train is selected, you can either override the default path or use a namespace that sorts first alphabetically.

## Reloading

Train definitions are loaded as part of Minecraft's data pack system. Changes take effect:

- When starting/loading a world
- After running the `/reload` command

Note that the starting train is only placed once when the world is first generated. Reloading the definition does not replace an already-placed train.

## Dependencies

Some train features (non-standard bogey types, custom track materials) may require the [Steam 'n' Rails](https://modrinth.com/mod/create-steam-n-rails) mod. If the schematic references blocks from mods that aren't installed, the mod logs warnings but still attempts to load the train.
