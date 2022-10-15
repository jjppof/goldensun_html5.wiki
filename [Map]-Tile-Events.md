## Description

This is the type of event that is placed on the map. Generally, this kind of event is fired when the hero reaches the position where an event of this type is placed. Use these events to make the hero jump, slide, climb, teleport, etc. Tile Events are always set as map properties. The property key should be in the following format: `tile_event/<unique_key_name>`. The property value is a JSON object as described below in this doc.

Example of a `"jump"` event:
```json
{
  "type": "jump",
  "x": 16,
  "y": 7,
  "activation_directions": "left",
  "activation_collision_layers": 2
}
```

### Jump

Description.

#### Properties
* **`type`** `[string]`: always `"jump"`.
* **`x`** `[number]`: the tile x position.
* **`y`** `[number]`: the tile y position.
* **`activation_direction`** `[string|array]`: directions which are possible to jump. It can be `"up"`, `"down"`, `"left"`, `"right"` or a mix of them.
* **`activation_collision_layers`** `[number|array]`: the collision layer(s) index which this event can be activated.
* **`initially_active`** `[bool|array]`: if it's initially active or not. If a bool is given, it will be set for all directions. If an array is given, you can specify if it's active for each direction. Array size and indexes must match with `activation_direction`.