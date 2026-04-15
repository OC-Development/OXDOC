# Blueprint System

Blueprints are items that unlock advanced crafting recipes. A recipe marked with a `blueprint` key is hidden or locked until the crafting player possesses the matching blueprint item in their inventory.

***

## How Blueprints Work

1. A `blueprint` item sits in the player's inventory.
2. The item has a `metadataKey`/`metadataValue` pair that identifies which recipe it unlocks.
3. When the player crafts a blueprint-locked recipe, `consume` % durability is subtracted from the blueprint item.
4. When the blueprint reaches 0 durability it is removed from the inventory.

This means a single blueprint can be used multiple times before it is consumed.

***

## Blueprint Configuration

In `data/crafting.lua`:

```lua
blueprints = {
    weapon_pistol = {
        item          = 'blueprint',       -- item name in items.lua
        metadataKey   = 'blueprint',       -- metadata field on the item
        metadataValue = 'weapon_pistol',   -- value that unlocks this recipe
        consume       = 0.05              -- 5% durability consumed per craft
    },
}
```

And the matching recipe on an advanced bench:

```lua
{
    name      = 'weapon_pistol',
    blueprint = 'weapon_pistol',    -- must match a key in blueprints{}
    xp        = { required = 36, reward = 22 },
    ingredients = { scrapmetal = 20, WEAPON_HAMMER = 0.05 },
    duration  = 7600,
    count     = 1,
}
```

***

## Giving a Blueprint to a Player

### Export (from another resource)

```lua
exports['ox_inventory']:giveBlueprintToPlayer(playerId, blueprintKey)
```

| Parameter | Type | Description |
|---|---|---|
| `playerId` | number | Server-side player source |
| `blueprintKey` | string | Key from the `blueprints` table in `crafting.lua` |

**Example:**

```lua
-- Give a pistol blueprint as a mission reward
exports['ox_inventory']:giveBlueprintToPlayer(source, 'weapon_pistol')
```

### Admin Command

```
/giveBlueprintToPlayer [playerId] [blueprintKey]
```

**Example:**

```
/giveBlueprintToPlayer 5 weapon_smg
```

This gives player with server ID `5` a blueprint item for the SMG recipe.

### ACE Permission

The admin command requires the following ACE:

```
add_ace group.admin command.giveBlueprintToPlayer allow
```

Add this to your `server.cfg`. Replace `group.admin` with whatever admin group you use.

***

## Default Blueprints

| Blueprint Key | Unlocks Recipe | Consume per Craft |
|---|---|---|
| `lockpick` | Lockpick | 5% |
| `weapon_bat` | Baseball Bat | 5% |
| `weapon_crowbar` | Crowbar | 5% |
| `weapon_wrench` | Wrench | 5% |
| `weapon_hatchet` | Hatchet | 5% |
| `weapon_hammer` | Hammer | 5% |
| `weapon_pistol` | Pistol | 5% |
| `weapon_smg` | SMG | 5% |

***

## Adding a New Blueprint

1. Add an entry to `blueprints` in `data/crafting.lua`.
2. Add `blueprint = 'your_key'` to the matching recipe.
3. Define the `blueprint` item in `data/items.lua` if it isn't already there.
4. Use the export or admin command to give the item to players.

```lua
-- crafting.lua
blueprints = {
    my_recipe = {
        item          = 'blueprint',
        metadataKey   = 'blueprint',
        metadataValue = 'my_recipe',
        consume       = 0.10,     -- 10% per craft = 10 uses per blueprint
    }
}

-- recipe in a bench type
{
    name      = 'my_item',
    blueprint = 'my_recipe',
    ...
}
```
