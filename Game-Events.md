## Description

Game Event is a type of event that controls the flow of the game. This class of events can interact and manipulate storage values, chars, interactable objects, start dialogs, get djinn and summons, control audio, set chests, create particles, generic sprites, and many more features. Game Events can be fired from Tile Events, NPC or Interactable Objects interaction, map changes, or other game events.

Example of a `"emoticon"` event followed by a `"dialog"` event:

```json
{
    "type": "emoticon",
    "emoticon": "unhappy",
    "finish_events": [{
        "type": "dialog",
        "dialog_info" : {
            "text": "Now I'm tired... Call me another day so I can teach you Warp."
        }
    }]
}
```

A Game Event always has to have the `"type"` property set to specify which type of event the engine is dealing with. Also, optionally, you can set the `"key_name"` property to give the event you're creating a unique name, so you can identify this event by this key name.

## Event types

### `"add_item_to_party"` event:

Adds an item to the party. The item might not be added if all inventories are full.

#### Properties
* **`item_key`** `[string]`: the item key name. Required property.
* **`quantity`** `[number]`: the quantity to be added. Optional property. Default value is `1`.

### `"audio_play"` event:

Plays a BGM or SFX audio.

#### Properties
* **`audio_type`** `[string]`: the type of audio you want to play. It must be `"sfx"` or `"bgm"`. Required property.
* **`audio_key`** `[string]`: the audio key name. Examples: `"madra_bgm"`, `"battle/heal_1"`. Required property.
* **`volume`** `[number]`: the execution volume. Optional property. Default value is `1`.
* **`loop`** `[boolean]`: whether the audio will loop when execution is finished. Only works for BGM audio type. Optional property. Default value is `true`.
* **`finish_events`** `[array]`: a list of Game Events that will be fired when audio execution finishes. Optional property.

### `"battle"` event:

Starts a battle.

#### Properties
* **`background_key`** `[string]`: the battle background key name. Required property.
* **`enemy_party_key`** `[string]`: the enemy party key name. Required property.

### `"branch"` event:

Checks and compare many kinds of values in the engine. The values to be checked can be literals, storage values, tile event, main char, hero, NPC, and interactable object properties values.

#### Properties
* **`condition`** `[string]`: the type of comparison that will be done between parties. Required property. Must be one of these:
  * `"="`: equal
  * `">="`: equal or greater
  * `"<="`: equal or less
  * `">"`: greater
  * `"<"`: less
  * `"!="`: different
* **`left_comparator_value`** `[object]`: the left side of the comparison. Required property.
  * **`type`** `[string]`: the type of the value: `"value"`, `"storage"`, `"game_info"`. Required property.
  * **`value`** `[string|boolean|number|object]`: the actual value. Required property. If you set the above `"type"` property as `"value"`, then you can set here a literal value of string, boolean, or number types. Otherwise, set an object with below properties:
    * **`type`** `[string]`: the type of object you want to retrieve the value from. It's only valid if you set the above `"type"` property as `"game_info"`. It must be one of the following values: `"char"` for main char info, `"hero"` for hero info, `"npc"` for NPC info, `"event"` for Tile Event info, and `"interactable_object"` for Interactable Object info. Optional property.
    * **`key_name`** `[string]`: the main char key name if you set the just above `"type"` property as `"char"`. Otherwise, if you set the topmost `"type"` property as `"storage"`, you have to set the storage key name. Optional property.
    * **`label`** `[string]`: the NPC, Interactable Object, or Tile Event unique key name if you set the just above `"type"` property as `"npc"`, `"event"` or `"interactable_object"`. Optional property.
    * **`property`** `[string]`: the property name that you want to retrieve if you're not getting a storage value. Examples: it can be `"max_hp"` if you dealing with main chars, it can be `"jumping"` if you're dealing with NPC or hero, or it can also be `"x"` if you're dealing with Tile Events. Optional property. See the list of accessible properties [here](https://github.com/jjppof/goldensun_html5/wiki/Game-Events/_edit#accessible-properties).
* **`right_comparator_value`** `[object]`: the right side of the comparison. Required property. For details, check `left_comparator_value` property description.
* **`events`** `[array]`: a list of Game Events that will be fired if the comparison gets satisfied. Required property.
* **`else_events`** `[array]`: a list of Game Events that will be fired if the comparison does not get satisfied. Optional property.

#### Examples
Checks if the storage key `alex_walked` is equal to `false`:
```json
{
    "type": "branch",
    "condition": "=",
    "left_comparator_value": {
        "type": "storage",
        "value": {
            "key_name": "alex_walked"
        }
    },
    "right_comparator_value": {
        "type": "value",
        "value": false
    },
    "events": [{}],
    "else_events": [{}]
}
```

Checks if Isaac's attack is greater than Garet's defense:
```json
{
    "type": "branch",
    "condition": ">",
    "left_comparator_value": {
        "type": "game_info",
        "value": {
            "type": "char",
            "key_name": "isaac",
            "property": "atk"
        }
    },
    "right_comparator_value": {
        "type": "game_info",
        "value": {
            "type": "char",
            "key_name": "garet",
            "property": "def"
        }
    },
    "events": [{}],
    "else_events": [{}]
}
```

Checks if Alex NPC y position is different from Tile Event labeled by `init_event_mars_lighthouse` y position:
```json
{
    "type": "branch",
    "condition": "!=",
    "left_comparator_value": {
        "type": "game_info",
        "value": {
            "type": "npc",
            "label": "alex",
            "property": "y"
        }
    },
    "right_comparator_value": {
        "type": "game_info",
        "value": {
            "type": "event",
            "label": "init_event_mars_lighthouse",
            "property": "y"
        }
    },
    "events": [{}],
    "else_events": [{}]
}
```

### `"camera_fade"` event:

Fades the camera in and out.

#### Properties
* **`fade_type`** `[string]`: the type of fade the camera will do. Must be one of the following: `"in"` or `"out"`. Required property.
* **`duration`** `[number]`: the duration of the fade transition in ms. Optional property. Default value is `500`.
* **`finish_events`** `[array]`: a list of Game Events that will be fired when fade is complete. Optional property.

### `"camera_follow"` event:

Toggles camera following. The camera can follow the hero, NPCs, or Interactable Objects.

#### Properties
* **`follow`** `[boolean]`: whether it's going to turn on or off the camera following. Optional property. Default value is `true`. If this property is set to `false`, no other property needs to be set.
* **`is_hero`** `[boolean]`: whether the camera will be following the hero or not. Optional property. Default value is `true`. If this property is set to `true`, `npc_label` and `io_label` properties can't be set.
* **`npc_label`** `[string]`: the unique NPC key name. Optional property. Don't set this property if `is_hero` property is set to true. If this property is set, `io_label` property can't be set.
* **`io_label`** `[string]`: the unique Interactable Object key name. Optional property. Don't set this property if `is_hero` property is set to true. If this property is set, `npc_label` property can't be set.
* **`transition_duration`** `[number]`: the transition duration in ms that the camera will take to translate from current position to the target when start following. Optional property. Default value is `0`.

### `"camera_move"` event:

Moves the camera freely by following a sequence of given positions.

#### Properties
* **`positions`** `[array]`: an array of objects containing the below properties that will designate the positions to be reached. Required property.
  * **`x`** `[number]`: the x position in px. Optional property. If not passed, will get the current camera x position.
  * **`y`** `[number]`: the y position in px. Optional property. If not passed, will get the current camera y position.
  * **`duration`** `[number]`: the transition duration in ms from current position to the position given at this point. Optional property. Default value is `500`.
  * **`easing`** `[string]`: the type of easing that the transition will follow. Optional property. Default value is `Linear.None` which is a linear transition. Available values for this property:
    * `"Linear.None"`
    * `"Quadratic.In"`
    * `"Quadratic.Out"`
    * `"Quadratic.InOut"`
    * `"Cubic.In"`
    * `"Cubic.Out"`
    * `"Cubic.InOut"`
    * `"Quartic.In"`
    * `"Quartic.Out"`
    * `"Quartic.InOut"`
    * `"Quintic.In"`
    * `"Quintic.Out"`
    * `"Quintic.InOut"`
    * `"Sinusoidal.In"`
    * `"Sinusoidal.Out"`
    * `"Sinusoidal.InOut"`
    * `"Exponential.In"`
    * `"Exponential.Out"`
    * `"Exponential.InOut"`
    * `"Circular.In"`
    * `"Circular.Out"`
    * `"Circular.InOut"`
    * `"Elastic.In"`
    * `"Elastic.Out"`
    * `"Elastic.InOut"`
    * `"Back.In"`
    * `"Back.Out"`
    * `"Back.InOut"`
    * `"Bounce.In"`
    * `"Bounce.Out"`
    * `"Bounce.InOut"`
* **`reset_follow`** `[boolean]`: whether the camera will return to follow the previous target that it was following. Optional property. Default value is `false`.
* **`return_to_target_duration`** `[number]`: sets the duration in ms of return transition to initial target that the camera was following previously. Optional property. Default value is `0`. This property is only valid if `reset_follow` property is set to true.
* **`finish_events`** `[array]`: a list of Game Events that will be fired when all camera movements are done. Optional property.

### `"camera_shake"` event:

Turns camera shake on or off.

#### Properties
* **`enable`** `[boolean]`: if true, it will enable camera shaking, otherwise will disable it. Required property.

### `"casting_aura"` event:

Turns psynergy casting aura on or off for an NPC or hero.

#### Properties
* **`enable`** `[boolean]`: if true, it will enable the casting aura, otherwise will disable it. Required property.
* **`is_npc`** `[boolean]`: if true, it will toggle the casting aura in an NPC. Required property.
* **`npc_label`** `[string]`: the NPC unique key name. Optional property. Don't set this property if `in_npc` is set to false.

### `"change_collision_layer"` event:

Changes the collision layer of the current map.

#### Properties
* **`target_collision_layer`** `[number]`: the target collision layer index. Required property.

### `"char_anim_play"` event:

Starts or stops a char animation.

#### Properties
* **`is_npc`** `[boolean]`: if true, it will set animation in an NPC. Required property.
* **`npc_label`** `[string]`: the NPC unique key name. Optional property. Don't set this property if `in_npc` is set to false.
* **`action`** `[string]`: the animation action key. Optional property. Only valid if `stop_animation` is not set or it's `false`.
* **`animation`** `[string]`: the animation key. Optional property. Only valid if `stop_animation` is not set or it's `false`.
* **`frame_rate`** `[number]`: the animation frame rate. Optional property. Only valid if `stop_animation` is not set or it's `false`. Default value is the animation default frame rate value.
* **`loop`** `[boolean]`: if true, the animation will loop. Optional property. Only valid if `stop_animation` is not set or it's `false`. Default value is `false`.
* **`stop_animation`** `[boolean]`: if true, the animation will be stopped instead of getting started. Optional property. Default value is `false`.
* **`reset_frame_on_stop`** `[boolean]`: if true, the animation will return to the first frame when stopped. Optional property. Only valid if `stop_animation` is set to `true`. Default value is `false`.
* **`finish_events`** `[array]`: a list of Game Events that will be fired when the animation is finished. Optional property. Only valid if `stop_animation` is not set or it's `false` and `loop` is set to `false`.

### `"char_exp"` event:

Sets or increments the experience points of a char.

#### Properties
* **`char_key`** `[string]`: the main char key name. Required property.
* **`control_type`** `[string]`: whether it's going to increment the current value by a certain amount or will set the given amount absolutely. It must be `"increment"` or `"set_value"` Required property.
* **`amount`** `[number]`: the number of experience points to be added or set. Required property.

### `"char_item_manipulation"` event:

Adds, removes, equips an item, or sets it broken or non-broken for a char.

#### Properties
* **`char_key`** `[string]`: the main char key name to have his/her items manipulated. Required property.
* **`control_type`** `[string]`: sets what type of item manipulation it's going to be. It must be `"add"`, `"set_equip"`, `"remove"`, or `"set_broken"`. Required property.
* **`item_key`** `[string]`: will add an item with this item key if `control_type` was set as `"add"`, otherwise will try to find the first item in inventory with this item key. Optional property. This property should not be set with `equip_slot` and `slot_index`.
* **`slot_index`** `[number]`: will try to select an item in the index given by this property. Optional property. This property should not be set with `equip_slot` and `item_key`.
* **`equip_slot`** `[string]`: will try to select an item in the equip slot set by this property. It must be one of these values: , `"weapon"`, `"head"`, `"chest"`, `"body"`, `"ring"`, `"boots"`, `"underwear"`, `"class_changer"`. Optional property. This property should not be set with `slot_index` and `item_key`.
* **`equip`** `[boolean]`: whether it's to equip or not the selected item. Optional property. Only valid if `control_type` was set with `"set_equip"` or `"add"`.
* **`broken`** `[boolean]`: whether it's to set the selected item as broken or not. Optional property. Only valid if `control_type` was set with `"set_broken"`.
* **`amount`** `[number]`: the number of items to be added or removed. Optional property. Only valid if `control_type` was set with `"remove"` or `"add"`.

### `"char_level_change"` event:

Sets the level of a char to a given value.

#### Properties
* **`target_char_key`** `[string]`: the main char key name to have his/her level changed. Required property.
* **`target_level_value`** `[number]`: the level value to be set. Required property.

### `"char_set_activation"` event:

Activates or deactivates an NPC or hero.

#### Properties
* **`is_npc`** `[boolean]`: if true, it will toggle activation in an NPC. Required property.
* **`npc_label`** `[string]`: the NPC unique key name. Optional property. Don't set this property if `in_npc` is set to false.
* **`activate`** `[boolean]`: if true, it will activate the char, otherwise it will deactivate. Required property.

### `"chest"` event:

This event type manages item-get through standard chests or boxes, pots, etc. It executes the item-get animation and shows the appropriate dialog boxes.

#### Properties
* **`item_key_name`** `[string]`: the item key name to be granted. Required property.
* **`quantity`** `[number]`: the number of items that will be granted. Optional property. Default value is `1`.
* **`custom_init_text`** `[string]`: the initial dialog text that will be shown when interacting with the chest. Optional property. Default value is for standard chests.
* **`no_chest`** `[boolean]`: if false, the engine will assume that the NPC that originated this event is a standard chest. Optional property. Default value is `false`.
* **`hide_on_finish`** `[boolean]`: if true, the NPC that originated this event will be hidden. Optional property. Default value is `false`.
* **`finish_events`** `[array]`: a list of Game Events that will be fired when the entire process is done. Optional property.

#### Examples

Madra standard chest:
```json
{
  "key_name": "chest",
  "storage_keys": {
    "animation": "adepts_clothes_chest"
  },
  "x": 14,
  "y": 3,
  "npc_type": "normal",
  "movement_type": "idle",
  "base_collision_layer": 2,
  "events": [{
    "type": "branch",
    "condition": "=",
    "left_comparator_value": {
      "type": "storage",
      "value": {
        "key_name": "adepts_clothes_chest"
      }
    },
    "right_comparator_value": {
      "type": "value",
      "value": "closed"
    },
    "events": [{
      "type": "chest",
      "item": "adepts_clothes",
      "finish_events": [{
        "type": "set_value",
        "event_value": {
          "type": "storage",
          "value": {
            "key_name": "adepts_clothes_chest",
            "value": "empty"
          }
        }
      }]
    }],
    "else_events": [{
      "type": "dialog",
      "dialog_info": {
        "text": "${HERO} checked the chest...${BREAK}but the chest was empty."
      }
    }]
  }]
}
```

[[assets/game_events/chest.gif]]

### `"colorize_char"` event:

Colorizes the char in a given color. It can also mix with grayscale levels in order to create a saturation effect.

#### Properties
* **`is_npc`** `[boolean]`: if true, it will colorize an NPC. Required property.
* **`npc_label`** `[string]`: the NPC unique key name. Optional property. Don't set this property if `in_npc` is set to false.
* **`color_key`** `[string]`: determines which color will be applied to the char. The value varies between 0 and 1 which represents the below color range. Optional property.

[[assets/game_events/color_range.png]]

* **`intensity`** `[string]`: the intensity of the colorization. The value varies between 0 and 1. Optional property.
* **`gray`** `[string]`: controls the saturation of the char. The value varies between 0 and 1. Optional property.

### `"control_bgm"` event:

Resumes, pauses, stops or sets BGM volume.

#### Properties
* **`control_type`** `[string]`: sets what you want to do with BGM. It must be `"resume"`, `"pause"`, `"stop"`, or `"set_volume"`. Required property.
* **`volume`** `[number]`: the volume to be set. Optional property. Only valid if `control_type` was set with `"set_volume"`.

### `"create_storage_var"` event:

Adds or remove a storage value. Good for creating auxiliary variables.

#### Properties
* **`add`** `[boolean]`: if true, will create a new storage var, otherwise, it will remove. Optional property. Default is `true`.
* **`var_name`** `[string]`: the storage var unique key name. Required property.
* **`initial_value`** `[string|number|boolean|object]`: the storage var initial value. Optional property. Only valid if `add` property was set with `true`. You can set here a literal value of string, boolean, or number types. Otherwise, in the case of `"position"` type, set an object with `"x"` and `"y"` properties designating the position values.

### `"custom_collision_body"` event:

Creates a custom collision body on the map. It can be a box, circle, or polygon. The collision body will be destroyed if the map gets changed.

#### Properties
* **`label`** `[string]`: the collision body unique key name. Required property.
* **`create`** `[boolean]`: if true, will create a body, otherwise it will destroy a body. Required property.
* **`x`** `[number]`: the x position of the body in px. Optional property. Only valid if `create` property was set with `true`.
* **`y`** `[number]`: the y position of the body in px. Optional property. Only valid if `create` property was set with `true`.
* **`body_type`** `[string]`: the type of the body to be created. It  must be one of the following: `"box"`, `"circle"`, or `"polygon"`. Optional property. Only valid if `create` property was set with `true`.
* **`properties`** `[object]`: the body properties. Optional property. Only valid if `create` property was set with `true`.
  * **`collision_layer`** `[number]`: the target collision layer for the body to be. Optional property. Default value is current map collision layer.
  * **`width`** `[number]`: the body width in px. Only valid if `body_type` property was set with `"box"`. Optional property.
  * **`height`** `[number]`: the body height in px. Only valid if `body_type` property was set with `"box"`. Optional property.
  * **`radius`** `[number]`: the body radius in px. Only valid if `body_type` property was set with `"circle"`. Optional property.
  * **`points`** `[array]`: list of position points in px to mount the polygon of the body (`[[x1, y1], [x2, y2], ... , [xn, yn]]`). Points values are relative to `x` and `y` properties. Only valid if `body_type` property was set with `"polygon"`. Optional property. Example `[[0,0],[49,15],[21,32]]` set in `x = 458` and `y = 492` position:

[[assets/game_events/custom_body.png]]

### `"destroyer"` event:

Destroys a game event. The target event must be labeled.

#### Properties
* **`target_event_key`** `[string]`: the Game Event unique key name. Required property.

### `"dialog"` event:

### `"djinn_get"` event:

### `"djinn_set_status"` event:

### `"emoticon"` event:

### `"face_direction"` event:

### `"generic_sprite"` event:

### `"grant_ability"` event:

### `"io_anim_play"` event:

### `"item_checks"` event:

### `"jump"` event:

### `"look"` event:

### `"map_blend_mode"` event:

### `"map_opacity"` event:

### `"move"` event:

### `"outline_char"` event:

### `"particles"` event:

### `"party_join"` event:

### `"permanent_status"` event:

### `"psynergy_stone"` event:

### `"set_char_collision"` event:

### `"set_io_collision"` event:

### `"set_party_coins"` event:

### `"set_value"` event:

* **`value`** `[string|boolean|number|object]`: the actual value. Required property. You can set here a literal value of string, boolean, or number types. Otherwise, if getting a storage value of `"position"` type, set an object with `"x"` and `"y"` properties designating the position values.

### `"storage_change"` event:

### `"summon"` event:

### `"tile_event_manage"` event:

### `"timer"` event:

### `"tint_char"` event:

### `"tint_map"` event:

## Accessible properties

### Hero

### NPC

### Interactable Object

### Tile Event

### Main Char
