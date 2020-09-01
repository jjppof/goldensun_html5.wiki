## Interactable objects

Description.

#### Properties
* **`key_name`** `[string]`: the interactable object key name.
* **`x`** `[number]`: the tile x position.
* **`y`** `[number]`: the tile y position.
* **`base_collider_layer`** `[number]`: the collision layer index where the object is.
* **`intermediate_collider_layer_shift`** `[number]`: this number will be added to `base_collider_layer`. Any related events that needs an intermediate layer will use this property.
* **`intermediate_collider_layer_shift`** `[number]`: this number will be added to `base_collider_layer`. Any related events that needs an intermediate layer will use this property.
* **`collider_layer_shift`** `[number]`: this number will be added to `base_collider_layer`. Any related events that needs an upper layer will use this property.
* **`block_stair_collider_layer_shift`** `[number]`: this number will be added to `base_collider_layer`. If this property is set, a collision block will be created in the resulting collision layer.
* **`allowed_tiles`** `[array]`: array of allowed tiles that the object can be positioned in:
  * **`x`** `[number]`: the tile x position.
  * **`y`** `[number]`: the tile y position.
* **`not_allowed_tiles`** `[array]`: array of tiles where related events won't be created:
  * **`x`** `[number]`: the tile x position.
  * **`y`** `[number]`: the tile y position.