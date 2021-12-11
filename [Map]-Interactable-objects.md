## Interactable objects

These are the properties that can be set when creating an Interactable Object in Tiled. Interactable object properties set here will override those ones in database file.

#### Properties

* **`key_name`** `[string]`: the interactable object key name.
* **`x`** `[number]`: the tile x position.
* **`y`** `[number]`: the tile y position.
* **`anchor_x`** `[number]`: x anchor of the sprite. 0 is 0%, 1 is 100%, [see](https://phaser.io/docs/2.6.2/Phaser.Sprite.html#anchor).
* **`anchor_y`** `[number]`: y anchor of the sprite. 0 is 0%, 1 is 100%, [see](https://phaser.io/docs/2.6.2/Phaser.Sprite.html#anchor).
* **`scale_x`** `[number]`: x scale of the sprite. 0 is 0%, 1 is 100%, [see](https://phaser.io/docs/2.6.2/Phaser.Sprite.html#scale).
* **`scale_y`** `[number]`: y scale of the sprite. 0 is 0%, 1 is 100%, [see](https://phaser.io/docs/2.6.2/Phaser.Sprite.html#scale).
* **`base_collider_layer`** `[number]`: the collision layer index where the object is.
* **`intermediate_collider_layer_shift`** `[number]`: this number will be added to `base_collider_layer`. Any related events that needs an intermediate layer will use this property.
* **`collider_layer_shift`** `[number]`: this number will be added to `base_collider_layer`. Any related events that needs an upper layer will use this property.
* **`block_stair_collider_layer_shift`** `[number]`: this number will be added to `base_collider_layer`. If this property is set, a collision block will be created in the resulting collision layer.
* **`allowed_tiles`** `[array]`: array of allowed tiles that the object can be positioned in:
  * **`x`** `[number]`: the tile x position.
  * **`y`** `[number]`: the tile y position.
* **`not_allowed_tiles`** `[array]`: array of tiles where related events won't be created:
  * **`x`** `[number]`: the tile x position.
  * **`y`** `[number]`: the tile y position.
* **`events_info`** `[object]`: some extra properties to be defined when describing the events that this object creates. These events are defined in the interactable objects database file by the `events` property. This database property is an array, so in order to identify which event an extra property that will be set here belongs, is necessary to specify the index of the event of the `event` array in database file. Example: `"events_info": {"0": "collision_layer_shift": 2}}`, so the event of index `0` will have the `collision_layer_shift` property set to `2`.
  * **`active`** `[bool]`: if it's initially active or not.
  * **`x_shift`** `[number]`: the amount of x shift in tile size relative to the event position.
  * **`y_shift`** `[number]`: the amount of y shift in tile size relative to the event position.
  * **`top_event_y_shift`** `[number]`: property only for `"climb"` type. The relative y position of the top side of the ladder.
  * **`collision_tiles_relative_pos`** `[array]`: property only for `"climb"` type. If necessary, create collision bodies around the stair. Positions are relative. `dynamic` property need to be set to true.
    * **`x`** `[number]`: x tile position relative to origin position.
    * **`y`** `[number]`: y tile position relative to origin position.
  * **`collision_layer_shift`** `[number]`: the event collision layer will be shifted by the amount passed by this property.
  * **`intermediate_collision_layer_shift`** `[number]`: property only for `"climb"` type. If there's a specific collision layer for climbing, use this property to specify the shift from the base collision layer.
  * **`activation_directions`** `[array]`: property only for `"rope"` type. The array of directions that this event can be activated. It can be `"up"`, `"down"`, `"left"` and `"right"`.
  * **`walk_over_rope`** `[bool]`: property only for `"rope"` type. If true, the hero will walk over the rope instead of climb.
  * **`rope_collision_layer`** `[number]`: property only for `"rope"` type. The rope specific collision layer.
  * **`dock_exit_collision_layer`** `[number]`: property only for `"rope"` type. The collision layer that the hero will be on exit of rope.
* **`allow_jumping_over_it`** `[boolean]`: if true, a jump event won't be stopped if the jump target location has this interactable object.
* **`allow_jumping_through_it`** `[boolean]`: if true, a jump event won't be stopped if the location between the jump start and target locations has this interactable object.