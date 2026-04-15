# Utility Slots

The utility panel adds **8 dedicated quick-access slots** to every player inventory. Each slot only accepts specific items and has a unique SVG icon overlay. The panel is displayed on the left side of the inventory UI.

***

## Default Slot Assignment

| Slot | Label | Accepted Items | Icon |
|---|---|---|---|
| 1 | Vest | `armour`, `heavyarmour` | vest.svg |
| 2 | Backpack | `backpack_small`, `backpack_medium`, `backpack_large` | backpack.svg |
| 3 | Phone | `phone` | phone.svg |
| 4 | Parachute | `parachute` | parachute.svg |
| 5 | Pocket | `pocket` | pocket1.svg |
| 6 | Tablet | `tablet` | tablet.svg |
| 7 | Keys | `keys` | keys.svg |
| 8 | Radio | `radio` | radio.svg |

To change which items are accepted by a slot, edit `items[n]` in `data/utility.lua`.

***

## Armor System

Slots 1 accepts armor items. Two types are configured by default:

### armour (Standard Vest)

| Property | Value |
|---|---|
| Protection value | 50 |
| Job restriction | None (any player) |
| Plate count | 2 |

### heavyarmour (Heavy Vest)

| Property | Value |
|---|---|
| Protection value | 100 |
| Job restriction | `police`, `sheriff`, `bcso`, `fib` |
| Plate count | 5 |

### Damage and Repair

```lua
armorDamageRate  = 0.5,   -- 0.5 durability lost per damage tick
armorRepairItems = {
    armor_repair_kit = 20,   -- repairs 20 durability per use
    armor_plates     = 20,
}
```

* `armorDamageRate` — float between `0.0` and `1.0`. Higher = armor degrades faster.
* `armorRepairItems` — map of item name → durability points restored per use.

### Adding a New Armor Type

```lua
armorItems = {
    my_armor = {
        value  = 75,
        jobs   = { 'army' },   -- empty table = no restriction
        plates = 3,
    }
}
```

Then add `'my_armor'` to `items[1]` so the vest slot accepts it, and define the item in `data/items.lua`.

***

## Backpack System

Slot 2 accepts backpack items. Each backpack opens as a **separate inventory** with its own slot count and weight limit.

### Default Backpacks

| Item | Slots | Max Weight | Prop Drawable |
|---|---|---|---|
| `backpack_small` | 50 | 50,000g | 40 |
| `backpack_medium` | 20 | 100,000g | 44 |
| `backpack_large` | 30 | 150,000g | 45 |

### Configuration

```lua
backpackItems = {
    backpack_small = {
        slots     = 50,
        weight    = 50000,
        blacklist = { 'backpack_small', 'backpack_medium', 'backpack_large' },
        component = { drawable = 40, texture = 0 },
    },
}
```

| Key | Description |
|---|---|
| `slots` | Number of inventory slots in the backpack |
| `weight` | Maximum carry weight in grams |
| `blacklist` | Items that cannot be placed inside (prevents backpack-in-backpack) |
| `component` | Ped component applied when the backpack is equipped |

### Visual Component

When `enableBackpackComponents = true`, equipping a backpack attaches the prop drawable to component slot 5 (Bag/parachute) of the player ped.

Set `enableBackpackComponents = false` to disable the visual entirely.

### Lock on Removal

```lua
lockBackpackRemovalWithItems = false
```

Set to `true` to prevent players from removing their backpack while it contains items. Players must empty it first.

***

## Changing Slot Count

To add or remove utility slots, change the `slots` number and update `items`, `labels` and `icons` accordingly:

```lua
slots = 6,   -- remove slots 7 and 8
items = {
    [1] = { 'armour', 'heavyarmour' },
    [2] = { 'backpack_small', 'backpack_medium', 'backpack_large' },
    [3] = { 'phone' },
    [4] = { 'parachute' },
    [5] = { 'pocket' },
    [6] = { 'tablet' },
},
```

***

## Disabling Utility Slots

Set `enabled = false` in `data/utility.lua`. The utility panel will not render and no reserved slots will be created.
