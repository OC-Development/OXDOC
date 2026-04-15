# Storage System

The storage system lets players place physical crates and safes in the world. Each storage unit is a separate inventory accessible only to players with the right job group. Placed units persist across server restarts.

***

## How It Works

1. A player with a storage item (`storage_small`, `storage_medium`, `storage_large`) in their inventory uses it to enter placement mode.
2. The gizmo interface (via `object_gizmo`) lets the player position and rotate the prop in the world.
3. On confirm, the server saves the unit to the database and registers an ox\_target interaction zone.
4. Authorised players (matching `groups`) can then open the storage by walking up to it.
5. The storage item is **returned** to the player when they pick the unit back up (configurable via `returnItem`).

***

## Storage Types

Three types are defined by default:

### small — Small Storage Crate

| Property | Value |
|---|---|
| Model | `prop_box_wood05a` |
| Spawn range | 35 m |
| Slots | 20 |
| Max weight | 50,000g |
| Placement item | `storage_small` |

### medium — Medium Storage Crate

| Property | Value |
|---|---|
| Model | `prop_mp_num_crate_01a` |
| Spawn range | 50 m |
| Slots | 35 |
| Max weight | 100,000g |
| Placement item | `storage_medium` |

### large — Large Storage Safe

| Property | Value |
|---|---|
| Model | `prop_gs_safe_01` |
| Spawn range | 50 m |
| Slots | 50 |
| Max weight | 200,000g |
| Placement item | `storage_large` |

***

## Adding a Custom Storage Type

```lua
types = {
    vault = {
        label = 'Bank Vault',
        model = 'prop_vault_door',
        spawnRange = 25.0,
        storage = {
            slots     = 100,
            maxWeight = 500000,
        },
        placement = {
            item       = 'storage_vault',
            returnItem = false,   -- vault is NOT returned on pickup (permanent)
        },
    }
}
```

***

## Pre-Placed Storage Units

Server-defined storage units (not placed by players) go in the `units` array. These persist permanently and cannot be moved.

```lua
units = {
    {
        name   = 'police_station_safe',
        type   = 'large',
        label  = 'Evidence Safe',
        groups = { police = 0 },   -- job access: police grade 0 and above
        points = {
            vec3(457.26, -987.11, 30.69),
        },
        blip = { id = 473, colour = 29, scale = 0.7 },
    }
}
```

| Key | Description |
|---|---|
| `name` | Unique identifier — also used as the inventory ID in the database |
| `type` | Storage type key from `types` |
| `label` | Display name shown when opening |
| `groups` | Job access map — `{ jobName = minimumGrade }`. Empty = any player |
| `points` | World positions where the model spawns |
| `blip` | Map blip config (`id`, `colour`, `scale`) |

### Default Pre-Placed Units

| Name | Type | Label | Job Access | Location |
|---|---|---|---|---|
| `general_store_storage` | small | General Store Storage | `shopkeeper` grade 0+ | `vec3(24.47, -1347.37, 29.5)` |
| `pillbox_medical_storage` | medium | Medical Supplies | `ambulance` grade 0+ | `vec3(12.14, -595.22, 30.63)` |
| `police_station_safe` | large | Evidence Safe | `police` grade 0+ | `vec3(457.26, -987.11, 30.69)` |

***

## Job Access (groups)

The `groups` field follows the same format used throughout ox\_inventory and ox\_lib:

```lua
groups = { police = 0, sheriff = 2 }
```

This means: police at grade 0 or above **or** sheriff at grade 2 or above can open this storage.

An empty `groups` table (`{}`) allows any player to open it.
