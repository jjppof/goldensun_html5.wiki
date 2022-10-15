## Description

This is the class of events that are placed on the map. Generally, this kind of event is fired when the hero reaches the position where an event of this type is placed. Use these events to make the hero jump, slide, climb, teleport, etc. Tile Events are set as map properties (and sometimes, Interactable Objects can also create some Tile Events automatically). The map property key should be in the following format: `tile_event/<unique_key_name>`. The map property value is a JSON object as described below in this doc.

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
* **`initial_disabled_directions`** `[string|array]`: list of directions that will be disabled initially. Values must be the following: `"right"`, `"up_right"`, `"up"`, `"up_left"`, `"left"`, `"down_left"`, `"down"`, `"down_right"` or `"all"`. Even though diagonal directions are allowed, some events don't support them, like jump events (see details on specific event type description). Optional property.
* **`activation_directions`** `[string|array]`: list of directions that will be active initially. Values must be the following: `"right"`, `"up_right"`, `"up"`, `"up_left"`, `"left"`, `"down_left"`, `"down"`, `"down_right"` or `"all"`. Even though diagonal directions are allowed, some events don't support them, like jump events (see details on specific event type description). The final list of activation directions will be this property value minus the list set in `initial_disabled_directions` property. Optional property. Default value is `"all"`.
* **`active_storage_key`** `[string]`: this event activation can be controlled by a boolean storage value. This property receives the storage key name to control activation. If this storage value is `false`, the entire event is deactivated, otherwise, it will be active based on `activation_directions` and `initial_disabled_directions` properties values. Optional property.
* **`affected_by_reveal`** `[boolean|array]`: if `true`, this event activation (on directions given by `activation_directions` and `initial_disabled_directions` properties) will be toggled on Reveal psynergy cast. Beyond a boolean, this property also accepts an array of specific directions that you want to be sensible to Reveal, in this case, values must be the following: `"right"`, `"up_right"`, `"up"`, `"up_left"`, `"left"`, `"down_left"`, `"down"`, or `"down_right"`. Optional property. Default value is `false`.

## Event types

### `"jump"` event:

