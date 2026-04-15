# UI Themes

The entire inventory UI colour scheme is controlled by a single line in `data/ui.lua`. Changing the theme updates accent colours, borders, glows, tab highlights and gradients across every panel simultaneously.

***

## Changing the Theme

Open `data/ui.lua` and change the `activeTheme` variable:

```lua
local activeTheme = "lime"   -- change this to any theme name below
```

Restart the resource (or `refresh` + `restart ox_inventory`) for the change to take effect.

***

## Available Themes

30 themes are built in:

| Theme Key | Primary Colour |
|---|---|
| `lime` | Lime green `#84cc16` |
| `emerald` | Emerald `#10b981` |
| `blue` | Blue `#3b82f6` |
| `purple` | Purple |
| `rose` | Rose |
| `orange` | Orange |
| `yellow` | Yellow |
| `cyan` | Cyan |
| `pink` | Pink |
| `silver` | Silver |
| `red` | Red |
| `teal` | Teal |
| `indigo` | Indigo |
| `violet` | Violet |
| `amber` | Amber |
| `sky` | Sky blue |
| `fuchsia` | Fuchsia |
| `green` | Green |
| `gold` | Gold |
| `slate` | Slate grey |
| `coral` | Coral |
| `mint` | Mint |
| `lavender` | Lavender |
| `crimson` | Crimson |
| `turquoise` | Turquoise |
| `maroon` | Maroon |
| `bronze` | Bronze |
| `electric` | Electric blue |
| `neon` | Neon green |
| `blood` | Blood red |

***

## Theme Variables

Each theme overrides a set of CSS custom properties applied to the root element. You can inspect or customise the full variable list in `data/ui.lua`:

| Variable | Controls |
|---|---|
| `--color-primary` | Main accent colour |
| `--color-primary-dark` | Darker shade of accent |
| `--color-primary-deep` | Deep background tint |
| `--color-body-scan` | Body scan animation line colour |
| `--color-slot-border-hover` | Slot border on mouse hover |
| `--color-tab-active-border` | Active category tab underline |
| `--color-tab-active-bg` | Active tab background fill |
| `--color-menu-highlight` | Context menu highlight row |
| `--accent` | Full-opacity accent (buttons, badges) |
| `--accent-label` | Item name label colour |
| `--drag-border` | Border colour while dragging an item |
| `--slot-hover-border` | Slot border on hover (empty slots) |
| `--slot-has-item-border` | Slot border when containing an item |
| `--accent-glow-28` | Glow at 28% opacity |
| `--accent-glow-08` | Glow at 8% opacity |
| `--accent-grad-35` | Gradient stop at 35% opacity |
| `--accent-grad-16` | Gradient stop at 16% opacity |
| `--accent-grad-0` | Gradient stop at 0% opacity (transparent) |

***

## Creating a Custom Theme

Add a new key to the `themes` table in `data/ui.lua` and set `activeTheme` to your key:

```lua
local activeTheme = "forest"

local themes = {
    forest = {
        ["--color-primary"]           = "#2d6a4f",
        ["--color-primary-rgb"]       = "45, 106, 79",
        ["--color-primary-dark"]      = "#1b4332",
        ["--color-primary-dark-rgb"]  = "27, 67, 50",
        ["--color-primary-deep"]      = "#081c15",
        ["--color-primary-deep-rgb"]  = "8, 28, 21",
        ["--color-body-scan"]         = "#52b788",
        ["--color-slot-border-hover"] = "#2d6a4f",
        ["--color-tab-active-border"] = "#2d6a4f",
        ["--color-tab-active-bg"]     = "#1b4332",
        ["--color-tab-active-bg-rgb"] = "27, 67, 50",
        ["--color-menu-highlight"]    = "#52b788",
        ["--color-menu-highlight-rgb"]= "82, 183, 136",
        ["--accent"]                  = "rgba(45, 106, 79, 1)",
        ["--accent-lime"]             = "#52b788",
        ["--accent-label"]            = "#95d5b2",
        ["--drag-border"]             = "#95d5b2",
        ["--slot-hover-border"]       = "#2d4a3e",
        ["--slot-has-item-border"]    = "#2a4038",
        ["--accent-glow-28"]          = "rgba(45, 106, 79, 0.28)",
        ["--accent-glow-08"]          = "rgba(45, 106, 79, 0.08)",
        ["--accent-grad-35"]          = "rgba(45, 106, 79, 0.35)",
        ["--accent-grad-16"]          = "rgba(45, 106, 79, 0.16)",
        ["--accent-grad-0"]           = "rgba(45, 106, 79, 0)",
    },
}
```
