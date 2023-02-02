## Special NPCs

In this tutorial, we'll be walking through how to add special types of NPC. There are some other types than regular NPCs, but some of them are just regular NPCs combined with specific types of Game Events, but since they're commonplace in the game, we'll be also talking about them.

### Healer

In order to add a healer NPC, just setting the `"npc_type"` to `"healer"` is enough when adding it to a map. Example:

```json
{
  "key_name": "healer_1",
  "x": 16,
  "y": 7,
  "movement_type": "idle",
  "npc_type": "healer",
  "avatar": "elder_healer",
  "base_collision_layer": 0,
  "back_interaction_message": "This a back interaction message!",
  "talk_range": 40
}
```

### Inn

In order to add an inn NPC, you not only need to set `"npc_type"` to `"inn"` when adding it to a map but also register an inn in `assets\dbs\inn_db.json` db file. This file will hold information of all types of inns you'll have in your game, each inn has its own unique key name. Use this key name in the `"inn_key"` property when adding an NPC to the map.

Example of `assets\dbs\inn_db.json`:

```json
[
  {
    "inn_id": "madra_inn",
    "cost": 6,
    "messages": {
      "welcome_message": "Welcome to our inn.",
      "price_message": "It's ${PRICE} coins for a room. Would you like to stay?",
      "cancel_message": "Please, come again.",
      "stay_message": "Please enjoy your stay.",
      "goodbye_message": "Have a nice trip!",
      "not_enough_coins": "You don't have enough coins."
    }
  }
]
```

Notice that you can use `${PRICE}` placeholder in the inn messages in order to place the actual inn cost.

Example of NPC:

```json
{
  "key_name": "village_1",
  "x": 69,
  "y": 11,
  "npc_type": "inn",
  "movement_type": "idle",
  "back_interaction_message": "This a back interaction message!",
  "avatar": "potion_shopkeeper",
  "inn_key": "madra_inn",
  "base_collision_layer": 0,
  "talk_range": 40
}
```

### Shop

### Djinn

#### Docile djinn

#### Agresiive djinn

### Summon

### Chest

#### Standard chest

#### Jars, boxes, etc

### Psynergy stone