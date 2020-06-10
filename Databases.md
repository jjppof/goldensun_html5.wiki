## Databases

Description.

### Interactable object

* **`type`** `[string]`: the type of the object. Available options: `"move"` and `"frost"`.
* **`shift_x`** `[number]`: x shift in px in the sprite.
* **`shift_y`** `[number]`: y shift in px in the sprite.
* **`anchor_x`** `[number]`: x anchor of the sprite. 0 is 0%, 1 is 100%, [see](https://phaser.io/docs/2.6.2/Phaser.Sprite.html#anchor).
* **`anchor_y`** `[number]`: y anchor of the sprite. 0 is 0%, 1 is 100%, [see](https://phaser.io/docs/2.6.2/Phaser.Sprite.html#anchor).
* **`body_radius`** `[number]`: the radius of the colliding body.
* **`send_to_back`** `[bool]`: if true, this sprite will always be positioned behind the hero.
* **`psynergy_keys`** `[array]`: array of psynergy keys that this object interacts with.
* **`pushable`** `[array]`: if true, this object can be pushed.
* **`initial_animation`** `[string]`: initial animation key name.
* **`actions`** `[array]`: array of objects describing the animations of this object:
  * **`frame_rate`** `[number]`: frame rate of the animations.
  * **`animations`** `[array]`: array of animations key name.
  * **`frames_count`** `[array]`: number of frames for each animation. Array size must match with previous property.
* **`events`** `[array]`: array of objects describing the events that this object creates:
  * **`type`** `[string]`:
    * `"jump"`: creates a single jump event. 
    * `"jump_around"`: create a series of jump events around the object.
  * **`active`** `[bool]`: if it's initially active or not.
  * **`collide_layer_shift`** `[number]`: the resulting event collision layer activation will be the sum of this property with the object collision layer.
  * **`x_shift`** `[number]`: x tile shift in the event.
  * **`y_shift`** `[number]`: y tile shift in the event.
  * **`dynamic`** `[bool]`: the [jump](https://github.com/jjppof/goldensun_html5/wiki/Events#jump) `dynamic` property.
  * **`is_set`** `[bool]`: the [jump](https://github.com/jjppof/goldensun_html5/wiki/Events#jump) `is_set` property.