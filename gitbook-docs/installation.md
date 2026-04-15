# Installation

## Requirements

| Dependency | Purpose |
|---|---|
| [ox\_inventory](https://github.com/overextended/ox_inventory) | Base inventory — v2 is a fork of this |
| [ox\_lib](https://github.com/overextended/ox_lib) | Notifications, callbacks, target zones, UI components |
| [oxmysql](https://github.com/overextended/oxmysql) | Database driver |
| [dm-throwitems](https://github.com/devmosaic/dm-throwitems) | Throw / place / pickup world item system |
| [object\_gizmo](https://github.com/devmosaic/object_gizmo) | 3D placement gizmo for storage/bench placement |

***

## server.cfg Load Order

Resources must start in this order:

```
ensure oxmysql
ensure ox_lib
ensure [ox]
ensure dm-throwitems
ensure object_gizmo
```

Place ox\_inventory inside a `[ox]` folder so all sub-resources resolve correctly.

***

## First-Time Setup

1. **Database** — Run the SQL in `setup/` against your database. This creates the `ox_inventory` items table and the `ox_storage` table for placed storage units.

2. **Items** — Add your item definitions to `data/items.lua`. Every item the server uses must have a row here.

3. **Config files** — Review and edit the files in `data/`:
   * `clothing.lua` — clothing slot layout and drawables
   * `rarity.lua` — rarity tier colours
   * `utility.lua` — utility slot items, armor values, backpack capacities
   * `crafting.lua` — bench types, recipes, XP rewards
   * `storage.lua` — storage types and pre-placed units
   * `shops.lua` — shop inventories, locations and target zones
   * `ui.lua` — active colour theme

4. **Start the server** and open a player inventory to verify the UI loads.

***

## Updating

1. Pull the latest version.
2. Check the `CHANGELOG.md` for any new config keys added to the `data/` files and merge them into your existing config.
3. Run any new SQL migration files in `setup/migrations/` if present.
4. Restart the resource.

> **Never overwrite your `data/` folder when updating** — it contains your server's configuration. Only merge new keys manually.
