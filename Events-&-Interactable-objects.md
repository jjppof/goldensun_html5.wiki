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
* **`initially_active`** `[bool]`: if it's initially active or not.
* **`is_set`** `[bool]`: It overlaps this event activation. It's like a master active.

## Interactable objects

#### Properties
* **`key_name`** `[string]`: the interactable object key name.
* **`x`** `[number]`: the tile x position.
* **`y`** `[number]`: the tile y position.
* **`base_collider_layer`** `[number]`: the collision layer index where the item is.
* **`allowed_tiles`** `[array]`: array of allowed tiles to the item be in:
  * **`x`** `[number]`: the tile x position.
  * **`y`** `[number]`: the tile y position.