# BlobLibInventoryAPI Documentation

The BlobInventoryAPI allows dynamic UI management

---

## InventoryDataRegistry

InventoryDataRegistry is used to maintain and register inventory configurations. It holds default locales, carriers, and event handlers for button clicks and inventory close events.

Use it to:
- Attach button-specific click events with `onClick(...)`
- Assign close events using `onClose(...)`.

Usage example snippet:
```java
BlobLibInventoryAPI inventoryAPI = BlobLibInventoryAPI.getInstance();
String inventoryName = "Plot-Helper";

var plotHelperRegistry = inventoryAPI.getInventoryDataRegistry(inventoryName);
plotHelperRegistry.onClick("Storage", event -> {
    // BlobInventoryClickEvent extends InventoryClickEvent
    Player player = (Player) event.getWhoClicked();
    System.out.println(player.getName() + " clicked on 'Storage' (" + inventoryName + ")");
});

// a key is used since it allows multiple close events
String closeKey = "close";
plotHelperRegistry.onClose(closeKey, (event, inventory) -> {
    Player player = (Player) event.getPlayer();
    System.out.println(player.getName() + " closed (" + inventoryName + ")");
});
```

---

## InventoryTrackerManager

InventoryTrackerManager handles tracking and managing player inventories. Its responsibilities include:
- Listening for inventory events (clicks, closure, and locale changes) by registering as a Bukkit event listener.
- Creating inventory trackers (both BlobInventoryTracker and MetaBlobInventoryTracker) when a player opens an inventory via methods such as `trackInventory(player, key)` and `trackMetaInventory(player, key)`.
- Updating the inventory tracker when a player's locale changes, ensuring the inventory interface is always up to date.
- Integrating with InventoryDataRegistry to process button click events within both the custom inventory and the player's own inventory.

Usage example snippet:
```java
// will start tracking
InventoryTrackerManager.trackInventory(player, "Plot-Helper");
```