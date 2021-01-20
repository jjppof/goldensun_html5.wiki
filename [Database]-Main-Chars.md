Database file for main chars. See an [example](https://github.com/jjppof/goldensun_html5/blob/master/assets/dbs/main_chars_db.json). This json file is an array of objects, each object corresponds to a main char.

### Properties

* **`key_name`** `[string]`: char unique key_name.
* **`name`** `[string]`: char name.
* **`actions`** `[array]`: spritesheet/animation info for each action of this char.
  * **`key`** `[string]`: action key name, it can be:
    * `"idle"`
    * `"walk"`
    * `"dash"`
    * `"climb"`
    * `"jump"`
    * `"push"`
    * `"cast"`
    * `"grant"`
    * `"battle"`
  * **`spritesheet`** `[string]`: relative path to the spritesheet json file.
  * **`spritesheet_img`** `[string]`: relative path to the spritesheet image file.
  * **`directions`** `[array]`: all the available directions that this spritesheet covers, it can be:
    * `"down"`
    * `"up"`
    * `"left"`
    * `"right"`
    * `"down_left"`
    * `"down_right"`
    * `"up_left"`
    * `"up_right"`
    * For more directions types, check the Isaac example.
  * **`directions_frames_number`** `[number|array]`: if it's an array, it has to have the same length as `directions` property array, for each direction specify the number of frames it has. But, if all directions have the same number of frames, just specify a number for it.
  * **`frame_rate`** `[number|array|array of array]`: the animations frame rate. If all directions animations has the same frame rate, just set a number for it. If each direction has a different frame rate, set it as an array with the direction property array length indicating a frame rate for each direction. If each frame of a direction animation has a different frame rate, but all the directions follow the same pattern, set it as an array of array containing the a frame rate for each frame (eg. `[[x, y, z]]`, for 3 frames). Finally, if all directions have different patterns of frame rate, set it as an array with directions length and, in each position of this array, set an array with the frame rate for each frame (eg. `[[a, b, c], [x, y, z]]`, for 2 directions of 3 frames).
  * **`loop`** `[boolean|array]`: if it's an array, it has to have the same length as `directions` property array, for each direction specify if the animation is going to loop or not. But, if all directions have the same behavior, just specify a boolean for it.
* **`walk_speed`** `[number]`: char walk speed.
* **`dash_speed`** `[number]`: char dash speed.
* **`climb_speed`** `[number]`: char climb speed.
* **`push_speed`** `[number]`: char push speed.
* **`hp_curve`** `[array]`: array of HP values for each level.
* **`pp_curve`** `[array]`: array of PP values for each level.
* **`atk_curve`** `[array]`: array of attack values for each level.
* **`def_curve`** `[array]`: array of defense values for each level.
* **`agi_curve`** `[array]`: array of agility values for each level.
* **`luk_curve`** `[array]`: array of luck values for each level.
* **`exp_curve`** `[array]`: array of required experience for each level.
* **`starting_level`** `[number]`: starting level of the char.
* **`base_level`** `[object]`:
    * **`venus`** `[number]`: base venus level of the char.
    * **`mercury`** `[number]`: base mercury level of the char.
    * **`mars`** `[number]`: base mars level of the char.
    * **`jupiter`** `[number]`: base jupiter level of the char.
* **`base_power`** `[object]`:
    * **`venus`** `[number]`: base venus power of the char.
    * **`mercury`** `[number]`: base mercury power of the char.
    * **`mars`** `[number]`: base mars power of the char.
    * **`jupiter`** `[number]`: base jupiter power of the char.
* **`base_resist`** `[object]`:
    * **`venus`** `[number]`: base venus resistance of the char.
    * **`mercury`** `[number]`: base mercury resistance of the char.
    * **`mars`** `[number]`: base mars resistance of the char.
    * **`jupiter`** `[number]`: base jupiter resistance of the char.
* **`innate_abilities`** `[array]`: array of innate abilities key names.
* **`in_party`** `[boolean]`: if true, this char is in the party.
* **`battle_scale`** `[number]`: this char battle sprite scale factor, 0 is 0%, 1 is 100%.
* **`battle_shadow_key`** `[string]`: the shadow key in `assets\images\spritesheets\battle\battle_shadows.json`.
* **`status_sprite_shift`** `[number]`: the shift from the char battle sprite top that will be applied to the status sprite.
* **`djinni`** `[array]`: array of the initial djinni key names.
* **`items`** `[array]`: array of the initial items.
  * **`key_name`** `[string]`: item key name.
  * **`quantity`** `[number]`: the item quantity.
  * **`equipped`** `[boolean]`: whether the item is equipped or not.
* **`battle_animations_variations`** `[object]`: whether this char has a battle animation variation for an ability.
  * **`{[ability key name]`** : **`[battle animation key name]}`**: create one of this pair for each variation.