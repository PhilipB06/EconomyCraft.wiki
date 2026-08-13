# EconomyCraft API v1

EconomyCraft API v1 lets server-side addon mods use the same economy rules as EconomyCraft itself.

The API is included in the normal EconomyCraft Fabric and NeoForge jars. Server owners do not install a separate API mod.

Public classes use this package:

```text
com.reazip.economycraft.api.v1
```

---

## What the API covers

- Read, add, remove or set a UUID's balance.
- Pay money from one UUID to another as one atomic operation.
- Use EconomyCraft's official money formatting.
- Resolve configured buy and sell prices for an item.
- Read price categories and their entries.
- Read leaderboard entries by UUID and balance.
- Attach an optional namespaced source to a mutation.
- Listen for successful balance changes.

The API works with UUIDs, including offline players. It does not perform permission checks for calling mods.

---

## Documentation

- [Getting started](Getting-Started.md)
- [Balances and payments](Balances-and-Payments.md)
- [Prices and leaderboard](Prices-and-Leaderboard.md)
- [Balance events](Balance-Events.md)
- [Complete API reference](API-Reference.md)

---

## Not part of API v1

Player shops, orders, deliveries, daily rewards, PvP handling, menus, commands, configuration, storage, scoreboards, placeholders and permissions remain internal to EconomyCraft.

There is no public balance-existence check, account object, transaction history, transaction ID, price editor, before-event or loader-specific API.
