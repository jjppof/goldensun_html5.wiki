## Events

### Jump

Description.

#### Properties
* **`type`** `[string]`: always `"jump"`.
* **`dynamic`** `[bool]`: if `true`, colliding blocks will be created arround its position. Use this for interactable objects.
* **`x`** `[number]`: the tile x position.
* **`y`** `[number]`: the tile y position.
* **`activation_direction`** `[string|array]`: directions which are possible to jump. It can be `"up"`, `"down"`, `"left"`, `"right"` or a mix of them.
* **`activation_collision_layers`** `[number|array]`: the collision layer(s) index which this event can be activated.
* **`initially_active`** `[bool|array]`: if it's initially active or not. If a bool is given, it will be set for all directions. If a array is given, you can specify if it's active for each direction. Array size and indexes must match with `activation_direction`.
* **`is_set`** `[bool]`: It overlaps this event activation. It's like a master active.

## Interactable objects

#### Properties
* **`key_name`** `[string]`: the interactable object key name.
* **`x`** `[number]`: the tile x position.
* **`y`** `[number]`: the tile y position.
* **`base_collider_layer`** `[number]`: the collision layer index where the item is.
* **`allowed_tiles`** `[array]`: array of allowed tiles that the object can be positioned in:
  * **`x`** `[number]`: the tile x position.
  * **`y`** `[number]`: the tile y position.
* **`not_allowed_tiles`** `[array]`: array of tiles where related events won't be created:
  * **`x`** `[number]`: the tile x position.
  * **`y`** `[number]`: the tile y position.