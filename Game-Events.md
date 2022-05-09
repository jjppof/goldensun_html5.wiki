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

### `"camera_fade"` event:

### `"camera_follow"` event:

### `"camera_move"` event:

### `"camera_shake"` event:

### `"casting_aura"` event:

### `"change_collision_layer"` event:

### `"char_anim_play"` event:

### `"char_exp"` event:

### `"char_item_manipulation"` event:

### `"char_level_change"` event:

### `"char_set_activation"` event:

### `"chest"` event:

### `"colorize_char"` event:

### `"control_bgm"` event:

### `"create_storage_var"` event:

### `"custom_collision_body"` event:

### `"destroyer"` event:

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

### `"storage_change"` event:

### `"summon"` event:

### `"tile_event_manage"` event:

### `"timer"` event:

### `"tint_char"` event:

### `"tint_map"` event:
