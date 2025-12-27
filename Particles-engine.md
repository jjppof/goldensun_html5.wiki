### Emitter properties

Emitter is the source location of the particles. You can also configure how the particles will be generated and emitted.

* **`x`** `[number|string]`: the x position of the emitter. In case of battle, you can set it as the following strings: `"caster"`, to get the x caster position; `"targets"`, to get the average x targets position. Required property.
* **`y`** `[number|string]`: the x position of the emitter. In case of battle, you can set it as the following strings: `"caster"`, to get the x caster position; `"targets"`, to get the average x targets position. Required property.
* **`shift_x`** `[number]`: the shift in x axis relative to the `x` position property. Useful when  `x` is set as string. Default is 0.
* **`shift_y`** `[number]`: the shift in y axis relative to the `y` position property. Useful when  `y` is set as string. Default is 0.
* **`position`** `[string]`: only valid for battle. Required property if it's for battle. It can be `"behind"` if the sprite is behind caster and target groups. `"between"` if the sprite is between the groups. Or `"over"` if the sprite is over the two groups.
* **`zone_key`** `[string]`: the zone id that this emitter will use to emit the particles. The zone anchor point will be placed on top of `x` and `y` properties.
* **`random_in_zone`** `[boolean]`: if a zone is set, this will emit the particles from random locations within the zone.
* **`render_type`** `[string]`: the type of particle this emitter will emit. Set `"pixel"` for "bullet" particle types of a solid color. Set `"sprite"` if the particles will come from a sprite. Required property.
* **`emitter_data_key`** `[string]`: the key name of the data object defined in particle `"data"` property that will tell which particle describer specification this emitter will use. Required property.
* **`show_trails`** `[boolean]`: if the particles will render trails while they move. Optional property. Default is `false`.
* **`trails_clear_factor`** `[number]`: the trail density that a moving particle will render. This property is only valid if `show_trails` is set to `true`. Optional property. Set values bigger than zero.
* **`pixel_size`** `[number]`: the size of the pixel particle type. This property is only valid if `render_type` is set to `"pixel"`. Optional property. Set values bigger than one.
* **`pixel_reducing_factor`** `[number]`: the reducing factor that will be applied to the particle. This property is only valid if `render_type` is set to `"pixel"`. Optional property. Set values bigger than one.
* **`pixel_is_rect`** `[boolean]`: if true, the pixel will be rendered as a square, otherwise a circle. This property is only valid if `render_type` is set to `"pixel"`. Optional property.
* **`render_white_core`** `[boolean]`: if true, it will render a white core inside the pixel particle. This property is only valid if `render_type` is set to `"pixel"`. Optional property.
* **`core_custom_color`** `[string]`: you can set a custom core color in the format `"rgb(r,g,b,a)"` where `r`, `g`, `b` vary between 0 and 255 and `a` between 0 and 1. This property is only valid if `render_white_core` is set to `true`. Optional property.
* **`particles_display_blend_mode`** `[string]`: the blend mode of the particles, it can be set as `"screen"` or `"none"`. Optional property. Default is `"none"`.
* **`total`** `[number]`: the number of particles that will be emitted. Default is 1.
* **`repeat`** `[number]`: the emitter will repeat the emission of the number of particles set in `total` by the number of times set in this property spaced out by the interval time set in `frequency`. Default is 1.
* **`frequency`** `[number]`: the interval time between each emission in ms.

#### Emitter `total`, `repeat`, and `frequency` properties explanation

On its own, a single emission setup will emit just one particle. But let's say you want to emit 30 particles, then you can use the total property:

```
{ total: 30 }
```

This will emit 30 particles all at the same time. A more common requirement is to emit the particles over a period of time. For this, you can use the repeat property:

```
{ repeat: 29, frequency: 500 }
```

The line above will emit 30 particles as well, but this time they will be spaced out by 500ms each (as controlled by the frequency). Why is the repeat value 29? It’s because emit always emits 1 particle as default, so you want to repeat that process another 29 times, giving you 30 emissions in total. You can combine repeat and total together:

```
{ total: 4, repeat: 9, frequency: 2500 }
```
 
Here, the emitter will emit 4 particles at once (the total property), then it will wait for 2.5 seconds (frequency) and emit another 4 particles. This process will repeat 9 times. By the end of it, the emitter will have emitted 40 particles in total (4 * 10).