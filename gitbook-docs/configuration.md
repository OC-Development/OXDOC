# Configuration

All configuration lives in the `data/` folder. Each file is a Lua table returned with `return { ... }`.

***

## data/items.lua

Defines every item available on the server.

```lua
['water'] = {
    label   = 'Water Bottle',
    weight  = 500,
    stack   = true,
    close   = true,
    rarity  = 'common',     -- ties into rarity.lua (optional)
    image   = 'water.png',
}
```

| Key | Type | Description |
|---|---|---|
| `label` | string | Display name shown in the UI |
| `weight` | number | Item weight in grams |
| `stack` | boolean | Whether multiple units stack in one slot |
| `close` | boolean | Close inventory when item is used |
| `rarity` | string | Rarity tier key from `rarity.lua` (optional) |
| `image` | string | Image file in `web/images/` |

***

## data/utility.lua

Controls the 8 utility quick-slots displayed on the left side of the inventory.

```lua
return {
    enabled  = true,
    slots    = 8,
    slotOffset = 1000,
    enableBackpackComponents = true,
    items = {
        [1] = { 'armour', 'heavyarmour' },
        [2] = { 'backpack_small', 'backpack_medium', 'backpack_large' },
        [3] = { 'phone' },
        [4] = { 'parachute' },
        [5] = { 'pocket' },
        [6] = { 'tablet' },
        [7] = { 'keys' },
        [8] = { 'radio' },
    },
    labels = {
        [1] = 'Vest', [2] = 'Backpack', [3] = 'Phone',
        [4] = 'Parachute', [5] = 'Pocket', [6] = 'Tablet',
        [7] = 'Keys', [8] = 'Radio',
    },
    armorItems = {
        armour      = { value = 50,  jobs = {},                                    plates = 2 },
        heavyarmour = { value = 100, jobs = { 'police', 'sheriff', 'bcso', 'fib' }, plates = 5 },
    },
    armorDamageRate  = 0.5,
    armorRepairItems = {
        armor_repair_kit = 20,
        armor_plates     = 20,
    },
    lockBackpackRemovalWithItems = false,
    backpackItems = {
        backpack_small  = { slots = 50,  weight = 50000,  blacklist = { ... }, component = { drawable = 40, texture = 0 } },
        backpack_medium = { slots = 20,  weight = 100000, blacklist = { ... }, component = { drawable = 44, texture = 0 } },
        backpack_large  = { slots = 30,  weight = 150000, blacklist = { ... }, component = { drawable = 45, texture = 0 } },
    },
}
```

| Key | Description |
|---|---|
| `slots` | Total number of utility slots (default `8`) |
| `slotOffset` | Internal slot ID start — do not change unless migrating data |
| `enableBackpackComponents` | Attach the backpack prop to the player's back when equipped |
| `items[n]` | Array of item names allowed in utility slot `n` |
| `armorItems` | Per-item armor values, job restrictions and plate counts |
| `armorDamageRate` | How fast armor degrades per damage event (0.0–1.0) |
| `armorRepairItems` | Item → repair amount pairs used by the repair action |
| `lockBackpackRemovalWithItems` | Block removing the backpack while it contains items |

***

## data/clothing.lua

Defines the 10 clothing slots, their GTA component/prop IDs and gender-specific empty drawables.

```lua
return {
    enabled    = true,
    slotOffset = 1200,
    layout = {
        left  = { 0, 1, 2, 3, 4 },
        right = { 5, 6, 7, 8, 9 },
    },
    slots = {
        male = {
            [0] = { label='Hat',     itemName='hat',     prop=0,      icon='hat',     empty={ drawable=-1, texture=0 } },
            [1] = { label='Mask',    itemName='mask',    component=1,  icon='mask',    empty={ drawable=0,  texture=0 } },
            -- ... (see clothing.md for full table)
        },
        female = {
            -- Same slot indices, different empty drawables
        }
    }
}
```

See [Clothing System](clothing.md) for the full reference.

***

## data/rarity.lua

Defines rarity tiers and their visual style.

```lua
return {
    Enabled = true,
    Levels = {
        common    = { label='Common',    text='#ffffff', color='#636363', background='radial-gradient(...)', animation=false },
        uncommon  = { label='Uncommon',  text='#84cc16', color='#84cc16', background='radial-gradient(...)', animation=false },
        rare      = { label='Rare',      text='#0ea5e9', color='#0ea5e9', background='radial-gradient(...)', animation=false },
        epic      = { label='Epic',      text='#c026d3', color='#c026d3', background='radial-gradient(...)', animation=false },
        legendary = { label='Legendary', text='#eab308', color='#eab308', background='radial-gradient(...)', animation=true  },
    }
}
```

See [Rarity System](rarity.md) for full usage.

***

## data/crafting.lua

Configures XP, blueprint items, bench types with recipes, and pre-placed bench locations.

See [Crafting System](crafting.md) for full reference.

***

## data/storage.lua

Configures storage crate types and pre-placed storage units (job-gated).

See [Storage System](storage.md) for full reference.

***

## data/shops.lua

Configures shop inventories, map locations, blips and ox\_target zones.

See [Shop System](shops.md) for full reference.

***

## data/ui.lua

Sets the active UI colour theme.

```lua
local activeTheme = "lime"  -- change this line only
```

See [UI Themes](ui-themes.md) for all 30 available themes.
