## Map general properties

Here are the dedscription of general properties of maps, layers, objects and tiles to be used in Tiled.
### Tiled Map properties

* **`world_map`** `[boolean]`: if true, will set this map as a World Map style. It basically activates mode7 and revelant scale factors.
* **`footprint`** `[boolean]`: if true, the hero will leave footprints on the floor.
* **`retreat_data`** `[object]`: the object containing the Retreat psynergy data.
  * **`x`** `[number]`: the tile x position to retreat.
  * **`y`** `[number]`: the tile y position to retreat.
  * **`collision_layer`** `[number]`: the destination collision layer to retreat.
  * **`direction`** `[string]`: the direction to be set when retreating. It can be `"right"`, `"up_right"`, `"up"`, `"up_left"`, `"left"`, `"down_left"`, `"down"` or `"down_right"`.
* **`real_tile_width`** `[number]`: the map tile width to be considered in the engine. This is useful when the tile size in Tiled is different from the desired one in the engine.
* **`real_tile_height`** `[number]`: the map tile height to be considered in the engine. This is useful when the tile size in Tiled is different from the desired one in the engine.
* **`game_events`** `[array]`: an array containing Game Event objects info. These events will be fired on map load. See [GameEvents] section to see how to fill this property.
* **`tile_event/[key_name]`** `[object]`: an object containing info about a Tile Event. `[key_name]` in property name can be replaced by anything. Repeat this property as much as needed. See [TileEvents] section to see how to fill this property.
* **`npc/[key_name]`** `[object]`: an object containing info about a NPC. `[key_name]` in property name can be replaced by anything. Repeat this property as much as needed. See [NPCs] section to see how to fill this property.
* **`interactable_object/[key_name]`** `[object]`: an object containing info about an Interactable Object. `[key_name]` in property name can be replaced by anything. Repeat this property as much as needed. See [InteractableObjects] section to see how to fill this property.

### Tiled Tile Layer properties

* **`over`** `[boolean|number|array]`: if it's a boolean and it's true, will set this layer over npc group. If it's a number, it represents a collision layer index, it will set this layer over npc group in this specified collision layer. If it's an array, it represents a list of collision layer indexes, it will set this layer over npc group in all collision layer indexes specified in this array.
* **`blend_mode`** `[string]`: specifies the blend mode of this layer. It can be `SCREEN` or `NORMAL`.
* **`reveal_layer`** `[boolean]`: if set to true, this layer will be initially invisible when mounting this map. When casting Reveal psynergy, this layer visibility will be toggled.

### Tiled Object Layer properties

By default, object layers are treated as collision layers, so every object you add to it will become a collision structure. If no property is passed, the object layer must have its name set as a value convertible to a number, this number will represent the collision index of the layer.
* **`encounter_zone`** `[boolean]`: if set to true, this layer will specify some encounter zones of the map. The zones by themselves are rectangle objects created in this layer.
* **`base_rate`** `[number]`: this is only valid if `encounter_zone` property is set to true. Specifies the base encounter rate of all zones in this layer. Zone base rates have priority over this one.
* **`bounding_box`** `[boolean]`: if set to true, this layer will specify the bounding boxes of this map. This is useful when a single Tiled map file has multiple maps on it. So if you want to lock the camera inside every map on this file, just create a rectangle object for each map delimiting their area.
* **`layer_index`** `[number]`: explicitly specifies the collision layer index of this layer. Can't be used with `join_with_layer` property.
* **`join_with_layer`** `[number]`: specifies which collision layer index you want to join this collision layer with. Can't be used with `layer_index` property.