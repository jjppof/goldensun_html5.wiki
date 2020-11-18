You can create a battle animation **WITHOUT PROGRAMMING KNOWLEDGE**, you just need to set up a **JSON file** (JSON is not a programming language, it's a data file just like CSV or XML are) with the animation recipe and a spritesheet for the graphics. Each animation has one json file and one spritesheet. The json file contains one object with the following properties.

### Files names pattern

#### Spritesheet
```
assets/images/abilities_animations/[battle_animation_key].png
assets/images/abilities_animations/[battle_animation_key].json
```
#### Recipe
```
assets/dbs/abilities_animations/[battle_animation_key]_db.json
```

`battle_animation_key` could be `ice` for Ice psynergy, for instance.

### Properties

[Example](https://github.com/jjppof/goldensun_html5/blob/master/assets/dbs/abilities_animations/ice_db.json) for Ice psynergy.

* **`key_name`** `[string]`: battle animation unique key_name.
* **`sprites`** `[array]`: the indexes of this array can be used on `sprite_index` property. See below.
  * **`key_name`** `[string]`: sprite key_name. The animation for this sprite will also have this key_name, see `animation_key` property under `play_sequence` property below.
  * **`per_target`** `[boolean]`: if it's going to be one sprite per battle target.
  * **`position`** `[string]`: can be `"behind"` if the sprite is behind caster and target groups. `"between"` if the sprite is between the groups. or `"over"` if the sprite is over the two groups.
  * **`count`** `[number]`: set a specific number of copies for this sprite to be created. Each copy has a different index that will be incremented up to the count number.
  * **`trails`** `[boolean]`: set to true if you want this sprite to have trails.
  * **`trails_mode`** `[string]`: the blend mode for the trails. It can be "normal" or "screen".
  * **`trail_frame_diff`** `[number]`: the frames number difference between the trails sprites.

* **`x_sequence`** `[array]`: controlling the `x` property of a sprite in pixels.
  * **`sprite_index`** `[string|number|array]`: the index of a sprite that you want this action to take place. A sprite index is the position number of a sprite inside the above `sprite` property. This property can also be a string: `"targets"` if you're referring to targets, `"caster"` if the caster, `"background"` if the background sprite. It can also be an array of any type before.
  * **`start_delay`** `[number|array]`: the initial delay in ms to this action takes place. The delay is always relative to the previous action for the current sprite. It can be an array of values if you set an array for `sprite_index`. The array length must match.
  * **`to`** `[string|number|array]`: the value you're targeting. The value can be `"target"` or an actual value. In the case of "target" is the corresponding property value of the central target. In the case of using `"target"`, a `"shift"` property is available to be added to the resulting value. It can be an array of values if you set an array for `sprite_index`. The array length must match.
  * **`shift`** `[number|array]`: the value to be added to the resulting value from `to` property. It can be an array of values if you set an array for `sprite_index`. The array length must match.
  * **`is_absolute`** `[boolean]`: whether the value given in `to` property is an absolute value.
  * **`tween`** `[string]`: the easing type of the animation. Types can be found [here](https://phaser.io/docs/2.6.2/Phaser.Easing.html). Example: `"Elastic.Out"`. In the case you're setting an instantly initial animation, set it to `"initial"`.
  * **`duration`** `[number|string]`: how low this animation is going to last in ms. If it's an instantly change, set it to `"instantly"`.
  * **`yoyo`** `[boolean]`: if `true`, the property will reach the `to` value, then return to its initial value.

* **`y_sequence`** `[array]`: controlling the `y` property of a sprite in pixels. Same properties as `x_sequence`.

* **`x_scale_sequence`** `[array]`: controlling the `scale.x` property of a sprite. 100% is 1. Same properties as `x_sequence`.

* **`y_scale_sequence`** `[array]`: controlling the `scale.y` property of a sprite. 100% is 1. Same properties as `x_sequence`.

* **`x_anchor_sequence`** `[array]`: controlling the `anchor.x` property of a sprite. 0 is the left, 1 is the right side of the sprite. Same properties as `x_sequence`.

* **`y_anchor_sequence`** `[array]`: controlling the `anchor.y` property of a sprite. 0 is the top, 1 is the bottom side of the sprite. Same properties as `x_sequence`.

* **`alpha_sequence`** `[array]`: controlling the `alpha` property of a sprite. Values between 0 and 1. Same properties as `x_sequence`.

* **`grayscale_sequence`** `[array]`: controlling the saturation of a sprite. Values between 0 and 1. Same properties as `x_sequence`.

* **`rotation_sequence`** `[array]`: controlling the `rotation` property of a sprite in rad. Same properties as `x_sequence` plus the one below.
  * **`direction`** `[string]`: it can be `"clockwise"`, `"counter_clockwise"` or `"closest"`.

* **`hue_angle_sequence`** `[array]`: controls the hue angle of a sprite in rad. Same properties as `rotation_sequence`.

The characters are placed along an ellipse. For the following properties, consider this image:

![goldedn_sun_html5_ellipse_axes](https://i.ibb.co/sq8DP8Z/ellipse.png)

* **`x_ellipse_axis_factor_sequence`** `[array]`: this property controls the major axis of the ellipses (green line in the picture) of a sprite that has its movement bound to this ellipse. Default value: 70. Same properties as `x_sequence` plus the one below.
  * **`force_stage_update`** `[boolean]`: if true, the stage will be updated while this property is changing.

* **`y_ellipse_axis_factor_sequence`** `[array]`: this property controls the minor axis of the ellipses (blue line in the picture) of a sprite that has its movement bound to this ellipse. Default value: 3.2. Same properties as `x_sequence` plus the one below.
  * **`force_stage_update`** `[boolean]`: if true, the stage will be updated while this property is changing.

* **`stage_angle_sequence`** `[array]`: controls the rotation of the stage in rad. Default position value is 0.7551327.
  * **`start_delay`** `[number]`: the initial delay in ms to this action takes place. The delay is always relative to the previous action.
  * **`to`** `[number|string]`: the value you're targeting. It can also be `"default"` to return to default position.
  * **`is_absolute`** `[boolean]`: whether the value given in `to` property is an absolute value.
  * **`direction`** `[string]`: it can be `"clockwise"`, `"counter_clockwise"` or `"closest"`.
  * **`tween`** `[string]`: the easing type of the animation. Types can be found [here](https://phaser.io/docs/2.6.2/Phaser.Easing.html). Example: `"Elastic.Out"`. In the case you're setting an instantly initial animation, set it to `"initial"`.
  * **`duration`** `[number|string]`: how low this animation is going to last in ms. If it's an instantly change, set it to `"instantly"`.

* **`play_sequence`** `[array]`: plays a sprite animation.
  * **`sprite_index`** `[string|number|array]`: the index of a sprite that you want this action to take place. A sprite index is the position number of a sprite inside the above `sprite` property. This property can also be a string: `"targets"` if you're referring to targets, `"caster"` if the caster, `"background"` if the background sprite. It can also be an array of any type before.
  * **`start_delay`** `[number|array]`: the initial delay in ms to this action takes place. The delay is always relative to the battle animation start. It can be an array of values if you set an array for `sprite_index`. The array length must match.
  * **`reverse`** `[boolean]`: if true, reverses the animation direction.
  * **`frame_rate`** `[number]`: animation frame rate.
  * **`repeat`** `[boolean]`: if true, the animation will keep repeating.
  * **`hide_on_complete`** `[boolean]`: if true, the sprite will be hidden after animation end.
  * **`wait`** `[boolean]`: if true, waits for this animation end before unsetting the current battle animation.
  * **`animation_key`** `[string]`: the sprite `key_name` that wat set in the `sprite` property. In the case `sprite_index` is `"caster"` or `"targets"`, you can use the following keys:
    * `"attack_back"`
    * `"attack_front"`
    * `"back"`
    * `"cast_back"`
    * `"cast_front"`
    * `"cast_init_back"`
    * `"cast_init_front"`
    * `"damage_back"`
    * `"damage_front"`
    * `"downed_back"`
    * `"downed_front"`
    * `"front"`

* **`blend_mode_sequence`** `[array]`: controls a sprite blend mode.
  * **`sprite_index`** `[string|number|array]`: the index of a sprite that you want this action to take place. A sprite index is the position number of a sprite inside the above `sprite` property. This property can also be a string: `"targets"` if you're referring to targets, `"caster"` if the caster, `"background"` if the background sprite. It can also be an array of any type before.
  * **`start_delay`** `[number|array]`: the initial delay in ms to this action takes place. The delay is always relative to the battle animation start. It can be an array of values if you set an array for `sprite_index`. The array length must match.
   * **`mode`** `[string]`: the blend mode. It can be `"screen"` or `"normal"`.

* **`tint_sequence`** `[array]`: tint a sprite.
  * **`sprite_index`** `[string|number|array]`: the index of a sprite that you want this action to take place. A sprite index is the position number of a sprite inside the above `sprite` property. This property can also be a string: `"targets"` if you're referring to targets, `"caster"` if the caster, `"background"` if the background sprite. It can also be an array of any type before.
  * **`start_delay`** `[number|array]`: the initial delay in ms to this action takes place. The delay is always relative to the battle animation start. It can be an array of values if you set an array for `sprite_index`. The array length must match.
   * **`value`** `[array]`: array of 3 values for RGB. Each value ranging from 0 to 1.  -1 values disable it.

* **`colorize_sequence`** `[array]`: colorize a sprite.
  * **`sprite_index`** `[string|number|array]`: the index of a sprite that you want this action to take place. A sprite index is the position number of a sprite inside the above `sprite` property. This property can also be a string: `"targets"` if you're referring to targets, `"caster"` if the caster, `"background"` if the background sprite. It can also be an array of any type before.
  * **`start_delay`** `[number|array]`: the initial delay in ms to this action takes place. The delay is always relative to the battle animation start. It can be an array of values if you set an array for `sprite_index`. The array length must match.
   * **`value`** `[value]`: Value ranging from 0 to 1. This range corresponds to the color spectrum starting on blue.  -1 values disable it.
   * **`colorize_intensity`** `[value]`: Value ranging from 0 to 1. This is the intensity of the colorize.

* **`custom_filter_sequence`** `[array]`: any custom filter that you may want to apply for a sprite.
  * **`sprite_index`** `[string|number|array]`: the index of a sprite that you want this action to take place. A sprite index is the position number of a sprite inside the above `sprite` property. This property can also be a string: `"targets"` if you're referring to targets, `"caster"` if the caster, `"background"` if the background sprite. It can also be an array of any type before.
  * **`start_delay`** `[number|array]`: the initial delay in ms to this action takes place. The delay is always relative to the battle animation start. It can be an array of values if you set an array for `sprite_index`. The array length must match.
   * **`filter`** `[string]`: The key name of your custom filter.
   * **`value`** `[?]`: The custom value.

* **`particles_sequence`** `[array]`: create particles in the animation.
   * **`start_delay`** `[number]`: Initial delay before emitting the particles.
   * **`emission_duration`** `[number]`: The total duration of your emission animation.
   * **`x`** `[number|string]`: The `x` position of the emitter. Can also be `"caster"` or `"targets"`.
   * **`y`** `[number|string]`: The `y` position of the emitter. Can also be `"caster"` or `"targets"`.
   * **`emit_x`** `[number]`: `x` controls the containers location, which updates all current particles. `emit_x` control the emission location relative to the `x` position.
   * **`emit_y`** `[number]`: `y` controls the container's location, which updates all current particles. `emit_y` control the emission location relative to the `y` position.
   * **`shift_x`** `[number]`: Adds a value to the final `x` position.
   * **`shift_y`** `[number]`: Adds a value to the final `y` position.
   * **`max_particles`** `[number]`: The max number of particles.
   * **`particle_key`** `[string]`: The particle sprite key. Must be set on `misc_animations_db.json`.
   * **`alpha`** `[number]`: Particles alpha value.
   * **`blend_mode`** `[string]`: Particles blend mode. Can be `"normal"` or `"screen"`.
   * **`frequency`** `[number]`: How often a particle is emitted in ms (if the emitter is started with explode = false).
   * **`explode`** `[boolean]`: Emitts all particles at once. If true, `frequency` will be ignored.
   * **`gravity`** `[number]`: Particles gravity value.
   * **`lifespan`** `[number]`: How long each particle lives once it is emitted in ms. Set lifespan to 0 for particles to live forever.
   * **`width`** `[number]`: Width of the Emitter. This is the region in which a particle can be emitted.
   * **`height`** `[number]`: Height of the Emitter. This is the region in which a particle can be emitted.
   * **`min_particle_speed`** `[object]`: The min particle speed.
     * **`x`** `[number]`: x speed.
     * **`y`** `[number]`: y speed.
   * **`max_particle_speed`** `[object]`: The max particle speed.
     * **`x`** `[number]`: x speed.
     * **`y`** `[number]`: y speed.
   * **`min_particle_scale`** `[number]`: The min particle scale for both `x` and `y`.
   * **`max_particle_scale`** `[number]`: The max particle scale for both `x` and `y`.
   * **`animation`** `[object]`: Defines how your particles should animate.
     * **`animation_key`** `[string]`: The animation key defined in `misc_animations_db.json`.
     * **`frame_rate`** `[number]`: The animation frame rate.
     * **`loop`** `[boolean]`: Whether the animation should loop or not.

#### Some builtin custom filters:
* `flame`: flame coloring the sprite. Value is boolean. True if you want to activate.
* `levels`: [levels of an image](https://developer.nvidia.com/sites/all/modules/custom/gpugems/books/GPUGems/gpugems_ch22.html). Value is an array of `[min, max, gamma]`. -1 values disable it.
* `color_blend`: blend a given color with the current one in the sprite. Value is an array of 3 values for RGB. Each value ranging from 0 to 1.  -1 values disable it.
