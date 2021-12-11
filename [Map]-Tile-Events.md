## Tile Events

### Jump

Description.

#### Properties
* **`type`** `[string]`: always `"jump"`.
* **`x`** `[number]`: the tile x position.
* **`y`** `[number]`: the tile y position.
* **`activation_direction`** `[string|array]`: directions which are possible to jump. It can be `"up"`, `"down"`, `"left"`, `"right"` or a mix of them.
* **`activation_collision_layers`** `[number|array]`: the collision layer(s) index which this event can be activated.
* **`initially_active`** `[bool|array]`: if it's initially active or not. If a bool is given, it will be set for all directions. If an array is given, you can specify if it's active for each direction. Array size and indexes must match with `activation_direction`.