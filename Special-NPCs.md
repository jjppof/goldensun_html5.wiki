## Special NPCs

In this tutorial, we'll be walking through how to add special types of NPC. There are some other types than regular NPCs, but some of them are just regular NPCs combined with specific types of Game Events, but since they're commonplace in the game, we'll be also talking about them.

### Healer

In order to add a healer NPC, just setting the `"npc_type"` to `"healer"` is enough to setup a healer NPC when adding it to a map. Example:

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

### Shop

### Djinn

#### Docile djinn

#### Agresiive djinn

### Summon

### Chest

#### Standard chest

#### Jars, boxes, etc

### Psynergy stone