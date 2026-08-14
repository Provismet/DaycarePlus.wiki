# Gameplay
Incubators are items used to incubate and hatch eggs. Each incubator has a capacity and a hatch rate; the capacity determines how many eggs the incubator can store and the hatch rate is how many eggs the incubator can process at once.

Eggs hatch over time, not steps, and the progress is visible via the egg's durability bar.

## Storage
Incubators act similarly to Ender Chests, each incubator is connected to a named storage and will process eggs from that storage. All default incubators, except gold, connect to a storage called `"main"`. The Gold Incubator instead connects to a separate storage called `"gold"`. This means that if you put eggs inside a Copper Incubator, you will still see them inside an Iron Incubator but not a Gold Incubator.

Additionally the strongest incubator you've ever opened will determine the properties of your egg storage for that type. If your `"main"` storage currently has copper properties, then opening an Iron Incubator for the first time will upgrade it to iron's properties. If you ever lose your Iron Incubator and are back on Copper again, your `"main"` storage (and thus the Copper Incubator) will still act as iron.

## Ownership
To prevent players from sharing incubators, the first player to use an incubator binds it to themselves. You cannot open an incubator owned by another player.

## Recipe
The recipes should all be visible with [EMI](https://modrinth.com/mod/emi). Players should be able to see any Polymer recipe in EMI if they have the following installed:
- [Polymer](https://modrinth.com/mod/polymer)
- [Polydex](https://modrinth.com/mod/polydex)
- [Polydex Bridge](https://modrinth.com/mod/polydex-bridge)

Otherwise the default recipes are:  
<img width="387" height="196" alt="image" src="https://github.com/user-attachments/assets/7685a7d8-c385-43c3-bf9d-3762520131a2" />  
<img width="383" height="197" alt="image" src="https://github.com/user-attachments/assets/dbba47f7-2bd9-4f6d-a4ee-24e4da4d2dc3" />  
<img width="428" height="197" alt="image" src="https://github.com/user-attachments/assets/a6496387-9964-4128-84a0-efba078d74e2" />  
<img width="428" height="196" alt="image" src="https://github.com/user-attachments/assets/3098ac38-cfbb-43a2-9bb5-77668761a8a4" />  
<img width="426" height="192" alt="image" src="https://github.com/user-attachments/assets/317d49a5-14d6-409f-a19b-9cacedd008e5" />

# Server Settings
The default incubator config is as follows:
```json
{
  "gold": {
    "capacity": 32,
    "eggs_to_tick_simultaneously": 32
  },
  "diamond": {
    "capacity": 96,
    "eggs_to_tick_simultaneously": 4
  },
  "copper": {
    "capacity": 8,
    "eggs_to_tick_simultaneously": 1
  },
  "iron": {
    "capacity": 64,
    "eggs_to_tick_simultaneously": 2
  },
  "netherite": {
    "capacity": 128,
    "eggs_to_tick_simultaneously": 8
  }
}
```

These settings can be edited to change the parameters of each incubator. New incubator tiers can also be created by adding additional JSON objects to the config.

A new "super" incubator can be added by adding this object the config. It won't receive an item in-game, but the `/give` command can be used to create an incubator that uses the "super" tier.
```json
  "super": {
    "capacity": 1024,
    "eggs_to_tick_simultaneously": 32
  }
```