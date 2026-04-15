# Clothing System

The clothing system adds 10 wearable slots to every player's inventory. Items equipped into these slots visually apply GTA components and props to the player model in real time.

***

## How It Works

* Each player has **10 reserved inventory slots** starting at offset `1200` (configurable via `slotOffset`).
* When a clothing item is dragged into a slot, the server validates that the item matches the slot's component/prop type, then applies the drawable to the player.
* Removing an item from a slot restores the model's default/empty drawable.
* The system detects the player's gender automatically and uses the correct drawable values for male and female models.

***

## Slot Layout

Slots are arranged in two columns in the UI. The default layout:

| Left column (slots 0–4) | Right column (slots 5–9) |
|---|---|
| 0 — Hat | 5 — Jacket |
| 1 — Mask | 6 — Torso |
| 2 — Glasses | 7 — Gloves |
| 3 — Necklace | 8 — Pants |
| 4 — Bag | 9 — Shoes |

You can reorder the columns in `data/clothing.lua`:

```lua
layout = {
    left  = { 0, 1, 2, 3, 4 },
    right = { 5, 6, 7, 8, 9 },
}
```

***

## Slot Definitions

Each slot entry has the following fields:

| Field | Type | Description |
|---|---|---|
| `label` | string | Display name in the UI |
| `itemName` | string | Category key — items tagged with this name are accepted by the slot |
| `component` | number | GTA ped component index (mutually exclusive with `prop`) |
| `prop` | number | GTA ped prop index (mutually exclusive with `component`) |
| `icon` | string | SVG icon name loaded from `web/src/assets/svg/` |
| `empty` | table | `{ drawable, texture }` applied when the slot is empty |
| `requires` | table | Optional — slot indices that must be filled before this slot accepts an item |

***

## Full Slot Table

### Male

| Slot | Label | Type | GTA Index | Empty Drawable |
|---|---|---|---|---|
| 0 | Hat | prop | 0 | -1 |
| 1 | Mask | component | 1 | 0 |
| 2 | Glasses | prop | 1 | -1 |
| 3 | Necklace | component | 7 | 0 |
| 4 | Bag | component | 5 | 0 |
| 5 | Jacket | component | 11 | 15 |
| 6 | Torso | component | 8 | 15 |
| 7 | Gloves | component | 3 | 15 (requires slots 5 & 6) |
| 8 | Pants | component | 4 | 21 |
| 9 | Shoes | component | 6 | 34 |

### Female

| Slot | Label | Type | GTA Index | Empty Drawable |
|---|---|---|---|---|
| 0 | Hat | prop | 0 | -1 |
| 1 | Mask | component | 1 | 0 |
| 2 | Glasses | prop | 1 | -1 |
| 3 | Necklace | component | 7 | 0 |
| 4 | Bag | component | 5 | 0 |
| 5 | Jacket | component | 11 | 15 |
| 6 | Torso | component | 8 | **2** |
| 7 | Gloves | component | 3 | 15 (requires slots 5 & 6) |
| 8 | Pants | component | 4 | **15** |
| 9 | Shoes | component | 6 | **35** |

> Gender detection is automatic — the system reads the player's ped model hash at login.

***

## Adding Clothing Items

In `data/items.lua`, give the item a `component` or `prop` metadata field matching the slot definition:

```lua
['jacket_black'] = {
    label     = 'Black Jacket',
    weight    = 300,
    stack     = false,
    close     = false,
    image     = 'jacket_black.png',
    -- clothing metadata (set when item is created)
    -- component = 11, drawable = X, texture = Y
}
```

When a player equips the item, the inventory system writes `component`, `drawable`, and `texture` into the item's metadata automatically. These values are read back when the player loads to restore their outfit.

***

## Gloves Dependency

Slot 7 (Gloves) has `requires = { 5, 6 }` — both the Jacket (slot 5) and Torso (slot 6) must be filled before gloves can be equipped. This mirrors the GTA clothing layer system where gloves are part of the arm component layered on top of torso and jacket.

***

## Disabling the Clothing System

Set `enabled = false` in `data/clothing.lua`. The clothing panel will not render and no reserved slots will be created. All items with clothing metadata will behave as regular inventory items.
