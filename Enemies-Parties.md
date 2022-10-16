Database file for enemies parties. See an [example](https://github.com/jjppof/goldensun_html5/blob/master/assets/dbs/enemies_parties_db.json). This json file is an array of objects, each object corresponds to a party.

### Properties

* **`key_name`** `[string]`: party unique key_name.
* **`name`** `[string]`: the party name.
* **`can_escape`** `[boolean]`: whether it can escape or not.
* **`members`** `[array]`: the members of the party.
  * **`key`** `[string]`: the enemy key name.
  * **`min`** `[number]`: the min number of this enemy in the party.
  * **`max`** `[number]`: the max number of this enemy in the party.
