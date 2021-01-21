Database file for interactable objects. See an [example](https://github.com/jjppof/goldensun_html5/blob/master/assets/dbs/interactable_objects_db.json). This json file is an array of objects, each object corresponds to an interactable object type. Interactable object properties set in the map will override these ones.

### Properties

* **`key_name`** `[string]`: the interactable object unique key name.
* **`shift_x`** `[number]`: x shift in px in the sprite.
* **`shift_y`** `[number]`: y shift in px in the sprite.
* **`anchor_x`** `[number]`: x anchor of the sprite. 0 is 0%, 1 is 100%, [see](https://phaser.io/docs/2.6.2/Phaser.Sprite.html#anchor).
* **`anchor_y`** `[number]`: y anchor of the sprite. 0 is 0%, 1 is 100%, [see](https://phaser.io/docs/2.6.2/Phaser.Sprite.html#anchor).
* **`scale_x`** `[number]`: x scale of the sprite. 0 is 0%, 1 is 100%, [see](https://phaser.io/docs/2.6.2/Phaser.Sprite.html#scale).
* **`scale_y`** `[number]`: y scale of the sprite. 0 is 0%, 1 is 100%, [see](https://phaser.io/docs/2.6.2/Phaser.Sprite.html#scale).
* **`body_radius`** `[number]`: the radius of the colliding body.
* **`collision_body_bevel`** `[number]`: collision bodies of interactable objects are not a circle by default. Use this property to set the bevel of the edges of the collision body.
* **`send_to_back`** `[bool]`: if true, this sprite will always be positioned behind the hero.
* **`psynergy_keys`** `[array]`: array of psynergy keys that this object interacts with and the type of the interaction.
  * **`[ability key name]`** `[object]`: ability key name as the object key
      * **`interaction_type`** `[string]`: the type of interaction between the interactable object and the psynergy, it can be:
        * `"once"`: can interact only once.
        * `"infinite"`: can interact multiple times.
* **`pushable`** `[array]`: if true, this object can be pushed.
* **`initial_animation`** `[string]`: initial animation key name.
* **`actions`** `[array]`: array of objects describing the animations of this object:
  * **`animations`** `[array]`: array of animations key name.
  * **`frame_rate`** `[number|array|array of array]`: the animations frame rate. If all animations have the same frame rate, just set a number for it. If each animation has a different frame rate, set it as an array with the animations property array length indicating a frame rate for each animation. If each frame of an animation has a different frame rate, but all the animations follow the same pattern, set it as an array of an array containing a frame rate for each frame (eg. `[[x, y, z]]`, for 3 frames). Finally, if all animations have different patterns of frame rate, set it as an array with animations property array length and, in each position of this array, set an array with the frame rate for each frame (eg. `[[a, b, c], [x, y, z]]`, for 2 animations of 3 frames).
  * **`frames_count`** `[number|array]`: if it's an array, it has to have the same length as `animations` property array, for each animation specify the number of frames it has. But, if all animations have the same number of frames, just specify a number for it.
  * **`loop`** `[boolean|array]`: if it's an array, it has to have the same length as `animations` property array, for each animation specify if the animation is going to loop or not. But, if all positions have the same behavior, just specify a boolean for it.
* **`events`** `[array]`: array of objects describing the events that this object creates:
  * **`type`** `[string]`:
    * `"jump"`: creates a single jump event. 
    * `"jump_around"`: create a series of jump events around the object.
    * `"climb"`: create four climb events corresponding to top/bottom entrance/exit.
  * **`active`** `[bool]`: if it's initially active or not.
  * **`x_shift`** `[number]`: x tile shift in the event.
  * **`y_shift`** `[number]`: y tile shift in the event.
  * **`dynamic`** `[bool]`: collision blocks will be created on demand.
  * **`is_set`** `[bool]`: it overlaps this event activation. It's like a master active.
  * **`top_event_y_shift`** `[number]`: property only for `"climb"` type. The relative y position of the last climb event.
  * **`collision_tiles_relative_pos`** `[array]`: property only for `"climb"` type. If necessary, create collision bodies around the stair. Positions are relative.
    * **`x`** `[number]`: x relative position.
    * **`y`** `[number]`: y relative position.
* **`spritesheet`** `[object]`: the spritesheet paths:
  * **`image`** `[string]`: the spritesheet image relative path.
  * **`json`** `[string]`: the spritesheet json relative path.