## Description

This is the type of event that is placed on the map. Generally, this kind of event is fired when the hero reaches the position where an event of this type is placed. Use these events to make the hero jump, slide, climb, teleport, etc. Tile Events are set as map properties (and sometimes, Interactable Objects can also create some Tile Events automatically). The map property key should be in the following format: `tile_event/<unique_key_name>`. The map property value is a JSON object as described below in this doc.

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

## Common properties

These are the properties that are common among all Tile Event types.

#### Properties
* **`type`** `[string]`: the Tile Event type. Required property.
* **`x`** `[number]`: the x tile position of the event. Required property.
* **`y`** `[number]`: the y tile position of the event. Required property.
* **`activation_collision_layers`** `[number|array]`: the activation collision layer or a list of these. Optional property. Default value is `0`.
* **`key_name`** `[string]`: optionally, you can set a unique key name for this event. This is useful when you want to identify this particular event when dealing with Game Events, for example. Optional property.

## Event types

### `"jump"` event:

