# Shop System

The shop system provides physical retail locations in the world. Each shop is a named inventory, displayed on the right side of the screen when a player interacts with the counter.

***

## How It Works

* Shop locations are defined with world coordinates and ox\_target zone data.
* When a player walks up to a target zone and interacts, the shop inventory opens on the right side.
* Players can buy items using their in-game currency (integrated with your economy resource via the bridge).
* Items support metadata — shops can sell the same base item with different metadata values (e.g., category tags).

***

## Shop Configuration Format

```lua
return {
    General = {
        name    = 'Shop',
        hideAll = false,    -- hide all category tabs
        blip = { id = 59, colour = 69, scale = 0.8 },
        inventory = {
            { name = 'burger',    price = 10,  metadata = { category = 'Food' } },
            { name = 'water',     price = 10,  metadata = { category = 'Drinks' } },
            { name = 'phone',     price = 500, metadata = { category = 'Electronics' } },
            { name = 'armour',    price = 300, metadata = { category = 'Equipment' } },
        },
        locations = {
            vec3(25.7, -1347.3, 29.49),
            vec3(-3038.71, 585.9, 7.9),
        },
        targets = {
            { loc = vec3(25.06, -1347.32, 29.5), length = 0.7, width = 0.5, heading = 0.0, minZ = 29.5, maxZ = 29.9, distance = 1.5 },
            { loc = vec3(-3039.18, 585.13, 7.91), length = 0.6, width = 0.5, heading = 15.0, minZ = 7.91, maxZ = 8.31, distance = 1.5 },
        }
    }
}
```

### Top-Level Keys

| Key | Description |
|---|---|
| `name` | Display name shown as the shop title |
| `hideAll` | `true` = hide all category filter tabs |
| `blip` | Map blip (`id`, `colour`, `scale`) |
| `inventory` | Array of items available to buy |
| `locations` | World coords — used for blip placement (one blip per location) |
| `targets` | ox\_target box zone definitions (one per counter) |

### Item Format

```lua
{ name = 'item_name', price = 100, metadata = { category = 'Food' } }
```

| Key | Description |
|---|---|
| `name` | Item name — must exist in `data/items.lua` |
| `price` | Cost in your server's currency |
| `metadata` | Any metadata written onto the item when purchased. `category` is used by the shop UI for filtering tabs |

***

## Default Shops

### General (convenience store)

Items: `burger`, `water`, `sprunk`, `phone`, `radio`, `bandage`, `lockpick`, `parachute`, `mustard`, `armour`

10 locations across the map (Sandy, Paleto, Blaine County, etc.)

### Liquor Store

Items: `water`, `cola`

7 locations

***

## Adding a New Shop

1. Add a new top-level key to `data/shops.lua`:

```lua
Weapons = {
    name    = 'Ammu-Nation',
    hideAll = false,
    blip    = { id = 110, colour = 1, scale = 0.8 },
    inventory = {
        { name = 'ammo_pistol', price = 50,  metadata = { category = 'Ammo' } },
        { name = 'weapon_pistol', price = 2500, metadata = { category = 'Weapons' } },
    },
    locations = {
        vec3(22.7, -1107.9, 29.8),
    },
    targets = {
        { loc = vec3(22.7, -1107.9, 29.8), length = 1.0, width = 0.5, heading = 90.0, minZ = 29.7, maxZ = 30.1, distance = 1.5 },
    }
}
```

2. Restart the resource (or use `refresh` if supported).

***

## Category Filtering

The `category` metadata key controls which filter tab an item appears under in the shop UI. Items with no `category` metadata appear under "All".

Common categories used:

| Category | Items |
|---|---|
| `Food` | Consumable food |
| `Drinks` | Beverages |
| `Medical` | Bandages, medkits |
| `Electronics` | Phone, tablet, radio |
| `Equipment` | Armor, parachute |
| `Tools` | Lockpick, screwdriver |
| `Weapons` | Firearms, melee |
| `Ammo` | Ammunition |
