# Robbing System

When a player opens another player's inventory (via the cuff/rob interaction), the right side of the screen shows three panels:

1. **Backpack** — the victim's regular inventory
2. **Utility Slots** — the victim's 8 utility quick-slots
3. **Clothing Slots** — the victim's 10 wearable clothing slots

All three panels support full drag-and-drop interaction. The robber can **steal from** and **place items into** the victim's utility and clothing slots.

***

## Opening Another Player's Inventory

The rob inventory is triggered by your job resource or an ox\_target interaction. The inventory type is sent as `otherplayer` or `inspect`. Once open, all three panels appear automatically if the victim has utility or clothing data.

***

## Utility Slot Robbery

The utility panel on the right mirrors the victim's equipped utility items.

### Steal from utility (drag to your inventory)

* Drag the item from the victim's utility panel to your own inventory.
* The item is removed from the victim's utility slot and placed in your inventory.
* The victim's visual component (e.g., backpack prop) is removed.

### Place into utility (drag from your inventory)

* Drag a compatible item from your inventory to the victim's utility slot.
* The item is validated against the slot's accepted item list.
* The item is removed from your inventory and placed in the victim's slot.

***

## Clothing Slot Robbery

The clothing panel on the right shows all 10 of the victim's clothing slots.

### Steal clothing (drag to your inventory)

* Drag a clothing item from the victim's clothing panel to your inventory.
* The item is removed from the victim's reserved clothing slot.
* The victim's clothing component is reset to the slot's empty drawable (e.g., bare torso).

### Place clothing (drag from your inventory to victim's slot)

* Drag a compatible clothing item from your inventory to the victim's clothing slot.
* The item is validated — it must have the matching component/prop type for that slot.
* The item is removed from your inventory and placed in the victim's reserved slot.
* The victim's clothing component is updated to the item's drawable.

***

## Security

All robbery operations are server-side validated:

* The server checks that the robber's inventory has `open` pointing to the victim's inventory ID — ensuring the robber actually has the victim's inventory open.
* Items are only transferred if the slot is compatible (correct component/prop type).
* For stealing, the slot must be occupied. For placing, the slot must be empty.
* If validation fails, an error notification is shown and no items are moved.

***

## Dependency

Gloves (slot 7) require both Jacket (slot 5) and Torso (slot 6) to be filled. Attempting to place gloves into an empty torso/jacket slot will fail validation.

***

## Panel Layout

Both the utility and clothing panels on the right side use the same visual design as the player's own panels:

* Dark background with rounded border
* Header with icon + label + collapse button
* 5-slot grid layout per row

The panels collapse independently. Collapsing does not affect the victim's inventory state.
