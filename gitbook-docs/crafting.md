# Crafting System

The crafting system allows players to place physical workbenches in the world, then use them to craft items from ingredients. It supports XP progression, blueprint-gated recipes, two built-in bench tiers, and admin-defined fixed bench locations.

***

## XP System

```lua
xp = {
    enabled      = true,
    hideLocked   = true,
    defaultReward = 0,
}
```

| Key | Description |
|---|---|
| `enabled` | Master switch for the XP system |
| `hideLocked` | Hide recipes the player hasn't unlocked yet (`false` = show but grey them out) |
| `defaultReward` | XP given for recipes that don't specify their own reward |

Every recipe defines its own XP gate and reward:

```lua
{
    name = 'weapon_bat',
    xp   = {
        required = 15,   -- player needs 15 XP before this recipe is available
        reward   = 12,   -- player gains 12 XP on craft
    }
}
```

***

## Blueprint Items

Blueprints are single-use (partially consumed) items that unlock specific recipes on the advanced bench. A recipe with `blueprint = 'key'` is hidden or locked until the player possesses the matching blueprint item.

```lua
blueprints = {
    weapon_bat = {
        item          = 'blueprint',    -- inventory item name
        metadataKey   = 'blueprint',    -- metadata field on the item
        metadataValue = 'weapon_bat',   -- value that unlocks this recipe
        consume       = 0.05            -- 5% durability consumed per craft
    },
}
```

The `blueprint` item is a generic item with metadata that identifies which recipe it unlocks. Durability decreases by `consume` each time the recipe is crafted. When it reaches 0, the blueprint is removed.

For giving blueprints to players, see [Blueprint System](blueprint.md).

***

## Bench Types

Bench types define the bench model, storage, and which recipes it can produce.

### basic

| Property | Value |
|---|---|
| Label | Basic Crafting Bench |
| Model | `prop_tool_bench02` |
| Spawn range | 35 m |
| Storage | 30 slots / 100,000g |
| Placement item | `bench_basic` (returned on pickup) |

The basic bench recipes are all unlocked from the start (XP required = 0):

`lockpick`, `bandage`, `phone`, `parachute`, `radio`, `armor_repair_kit`, `armor_plates`, `armour`, `heavyarmour`, `backpack_small`, `backpack_medium`, `backpack_large`

### advanced

| Property | Value |
|---|---|
| Label | Advanced Crafting Bench |
| Model | `xm3_prop_xm3_bench_04b` |
| Spawn range | 50 m |
| Storage | 45 slots / 150,000g |
| Placement item | `bench_advanced` (returned on pickup) |

Advanced bench recipes all require both an XP gate and a blueprint:

| Recipe | XP Required | Blueprint |
|---|---|---|
| `weapon_bat` | 15 | `weapon_bat` |
| `weapon_crowbar` | 20 | `weapon_crowbar` |
| `weapon_wrench` | 25 | `weapon_wrench` |
| `weapon_hatchet` | 28 | `weapon_hatchet` |
| `weapon_hammer` | 32 | `weapon_hammer` |
| `weapon_pistol` | 36 | `weapon_pistol` |
| `weapon_smg` | 48 | `weapon_smg` |

***

## Adding a Custom Bench Type

```lua
types = {
    medical = {
        label     = 'Medical Bench',
        model     = 'prop_drug_package_02',
        spawnRange = 30.0,
        storage = {
            slots     = 20,
            maxWeight = 75000,
        },
        placement = {
            item       = 'bench_medical',
            returnItem = true,
        },
        recipes = {
            {
                name        = 'medikit',
                ingredients = { scrapmetal = 8, WEAPON_HAMMER = 0.05 },
                duration    = 6000,
                count       = 1,
                xp          = { required = 0, reward = 10 },
            },
        }
    }
}
```

***

## Recipe Format

```lua
{
    name        = 'lockpick',
    ingredients = {
        scrapmetal   = 5,          -- 5 units consumed
        WEAPON_HAMMER = 0.05       -- 5% durability consumed from a hammer
    },
    duration    = 5000,            -- craft time in milliseconds
    count       = 2,               -- units produced per craft
    xp          = { required = 0, reward = 5 },
    blueprint   = 'lockpick',      -- optional: blueprint key required
}
```

| Key | Description |
|---|---|
| `name` | Item name to produce (must exist in `items.lua`) |
| `ingredients` | Map of item/weapon → amount consumed. Weapons use their spawn name in caps |
| `duration` | Craft animation duration in milliseconds |
| `count` | How many items are produced per craft |
| `xp.required` | Minimum crafting XP to see/use this recipe |
| `xp.reward` | Crafting XP awarded on success |
| `blueprint` | Blueprint key from `blueprints` table (optional) |

***

## Pre-Placed Bench Locations

Fixed server-defined benches (not placed by players) go in the `benches` array:

```lua
benches = {
    {
        name   = 'mechanic_workshop',
        type   = 'advanced',
        groups = { mechanic = 0, mechanic2 = 0 },   -- job/grade access
        points = {
            vec3(-1152.95, -2002.26, 12.18),
        },
        zones = {
            {
                coords   = vec3(-1152.95, -2002.26, 12.18),
                size     = vec3(3.8, 1.05, 0.15),
                distance = 1.5,
                rotation = 315.01,
            },
        },
        blip = { id = 566, colour = 31, scale = 0.8 },
    }
}
```

| Key | Description |
|---|---|
| `name` | Unique identifier |
| `type` | Bench type key from `types` |
| `groups` | Job access map — `{ jobName = minimumGrade }`. Empty = any player |
| `points` | World positions where the bench model spawns |
| `zones` | ox\_target interaction zones at each point |
| `blip` | Map blip config (`id`, `colour`, `scale`) |
