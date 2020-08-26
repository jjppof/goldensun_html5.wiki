You can create a battle animation without programming, you just need to set up a json file with the animation recipe and a spritesheet for the graphics. Each animation has one json file and one spritesheet. The json file contains one object with the following properties.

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

* **`key_name`** `[string]`: animation unique key_name.
* **`sprites`** `[array]`:
  * **`key_name`** `[string]`: sprite key_name. The animation for this sprite will also have this key_name.
  * **`per_target`** `[boolean]`: if it's going to be one sprite per battle target.
  * **`position`** `[string]`: can be `"behind"` if the sprite is behind caster and target groups. `"between"` if the sprite is between the groups. or `"over"` if the sprite is over the two groups.
  * **`count`** `[number]`: set a specific number of copies for this sprite to be created.
  * **`trails`** `[boolean]`: set to true if you want this sprite to have trails.
  * **`trails_mode`** `[string]`: the blend mode for the trails. It can be "normal" or "screen".
  * **`trail_frame_diff`** `[number]`: the frames number difference between the trails sprites.

