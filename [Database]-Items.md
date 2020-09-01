Database file for items. See an [example](https://github.com/jjppof/goldensun_html5/blob/master/assets/dbs/items_db.json). This json file is an array of objects, each object corresponds to an item.

### Properties

* **`key_name`** `[string]`: item unique key_name.
* **`name`** `[string]`: item name.
* **`type`** `[string]`: item type, it can be:
  * `"weapons"`
  * `"armor"`
  * `"chest_protector"`
  * `"head_protector"`
  * `"leg_protector"`
  * `"ability_grantor"`
  * `"lucky_charm"`
  * `"ring"`
  * `"underwear"`
  * `"shirt`
  * `"general_item"`
* **`description`** `[string]`: item description.
* **`use_type`** `[string]`: sets how the item is used. It can be:
  * `"multiple_uses"`
  * `"single_use"`
  * `"breaks_when_use"`
  * `"no_use"`
* **`curses_when_equipped`** `[boolean]`: if true, the item curses when equipped.
* **`cant_be_removed`** `[boolean]`: if true, when equipped, can't be removed.
* **`rare_item`** `[boolean]`: if true, the item is rare.
* **`imporant_item`** `[boolean]`: if true, the item is important.
* **`carry_up_to_30`** `[boolean]`: if true, this item can be aggregated up to 30.
* **`attribute`** `[string]`: can be `"no_element"` (default), `"venus"`, `"mercury"`, `"mars"` or `"jupiter"`.
* **`unleash_ability`** `[string]`: if this item unleashes an ability, set its key name.
* **`unleash_rate`** `[number]`: the unleash rate, values between 0 and 1.
* **`use_ability`** `[string]`: if this item can be used, set the ability key name that's is going to be used.
* **`equipable_chars`** `[array]`: array of main chars key names which this item can equip.
* **`price`** `[number]`: this item price in coins, value must be an integer.
* **`granted_ability`** `[string]`: the ability that is granted when you equip this item.