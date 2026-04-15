# Rarity System

The rarity system applies visual tiering to inventory slots — border glow, background gradient, animated pulse — based on a `rarity` field set on each item in `data/items.lua`.

***

## Default Tiers

| Key | Label | Text Colour | Border/Glow | Animation |
|---|---|---|---|---|
| `common` | Common | `#ffffff` white | `#636363` grey | None |
| `uncommon` | Uncommon | `#84cc16` lime | `#84cc16` lime | None |
| `rare` | Rare | `#0ea5e9` sky blue | `#0ea5e9` sky blue | None |
| `epic` | Epic | `#c026d3` purple | `#c026d3` purple | None |
| `legendary` | Legendary | `#eab308` gold | `#eab308` gold | Pulsing glow |

***

## Assigning Rarity to an Item

Add a `rarity` key to any item in `data/items.lua`:

```lua
['weapon_pistol'] = {
    label  = 'Pistol',
    weight = 1000,
    stack  = false,
    rarity = 'rare',    -- <-- rarity key
}

['dragon_sword'] = {
    label  = 'Dragon Sword',
    weight = 2500,
    stack  = false,
    rarity = 'legendary',
}
```

Items without a `rarity` field use the `common` style by default.

***

## Customising Tiers

Every property of every tier is editable in `data/rarity.lua`.

```lua
Levels = {
    legendary = {
        label      = 'Legendary',
        text       = '#eab308',     -- item name colour in the slot
        color      = '#eab308',     -- border glow colour
        background = 'radial-gradient(#00000000, #a1620725)',  -- slot background
        animation  = true,          -- enable pulsing glow
    },
}
```

| Field | Description |
|---|---|
| `label` | Badge text shown in the rarity tooltip |
| `text` | CSS colour of the item name label |
| `color` | CSS colour of the slot border glow and rarity badge |
| `background` | Any valid CSS `background` value — gradients, solid colours |
| `animation` | `true` = animated pulsing glow (best reserved for top tier) |

***

## Adding Custom Tiers

You can add any number of new tiers by adding a new key to `Levels`:

```lua
divine = {
    label      = 'Divine',
    text       = '#ff0080',
    color      = '#ff0080',
    background = 'radial-gradient(#00000000, #ff008030)',
    animation  = true,
},
```

Then assign `rarity = 'divine'` to items in `items.lua`. No other changes required.

***

## Disabling the Rarity System

Set `Enabled = false` in `data/rarity.lua`. All items will render with the plain `common` slot style regardless of their `rarity` field.
