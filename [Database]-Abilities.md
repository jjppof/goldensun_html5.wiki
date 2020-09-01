Database file for abilities. See an [example](https://github.com/jjppof/goldensun_html5/blob/master/assets/dbs/abilities_db.json). This json file is an array of objects, each object corresponds to an ability.

### Properties

* **`key_name`** `[string]`: item unique key_name.
* **`name`** `[string]`: ability name.
* **`description`** `[string]`: the ability description.
* **`type`** `[string]`: the ability type, it can be:
  * `"healing"`
  * `"effect_only"`
  * `"added_damage"`
  * `"multiplier"`
  * `"base_damage"`
  * `"summon"`
  * `"utility"`
  * `"direct_damage"`
* **`element`** `[string]`: can be `"no_element"` (default), `"venus"`, `"mercury"`, `"mars"` or `"jupiter"`.
* **`battle_target`** `[string]`: the target of this ability, it can be:
  * `"no_target"`
  * `"ally"`
  * `"enemy"`
  * `"user"` (the one who is casting)
* **`range`** `[number|string]`: the targets count. It can be 1, 3, 5, 7, 9, 11 or "all".
* **`pp_cost`** `[number]`: the PP cost to use this ability.
* **`ability_power`** `[number]`: the power of this ability used in the battle formulas.
* **`effects_outside_battle`** `[boolean]`: if true, this ability can also be used outside battle.
* **`is_battle_ability`** `[boolean]`: if true, this ability can be used in battle.
* **`is_field_psynergy`** `[boolean]`: if true, this ability can be used in the world.
* **`ability_category`** `[string]`: the category of this ability, it can be:
  * `"psynergy"`
  * `"djinn"`
  * `"summon"`
  * `"item"`
  * `"weapon_unleash"`
  * `"normal"`
* **`battle_animation_key`** `[string]`: the battle animation key name.
* **`has_animation_variation`** `[boolean]`: if this ability has battle animation variations which depends on the caster, this property must be set to true.
* **`has_critical`** `[boolean]`: if this ability produces critical, this property must be set to true.
* **`crit_mult_factor`** `[number]`: the critical multiplication factor to be used in the battle formulas if this ability produces critical.
* **`can_switch_to_unleash`** `[boolean]`: if true, this ability can be switched to an item unleash ability.
* **`can_be_evaded`** `[boolean]`: if true, this ability can be evaded.
* **`priority_move`** `[boolean]`: if true, this ability has priority to start first when calculating the abilities order in the battle turn start.
* **`msg_type`** `[string]`: the message type that this ability shows on battle log, it can be:
  * `"cast"`
  * `"attack"`
  * `"use"`
  * `"summon"`
  * `"unleash"`
  * `"defend"`
  * `"item_unleash"`
  * `"set_djinn"`
  * `"no_msg"`
* **`affects_pp`** `[boolean]`: if true, this ability will affect PP instead of HP.