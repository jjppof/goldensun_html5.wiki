Database file for summons. See an [example](https://github.com/jjppof/goldensun_html5/blob/master/assets/dbs/summons_db.json). This json file is an array of objects, each object corresponds to a summon.

### Properties

* **`key_name`** `[string]`: summon unique key_name. This key name must match with the corresponding ability key_name.
* **`available`** `[boolean]`: `true` if this summon is natively available.
* **`requirements`** `[object]`: the requirements to unleash the summon.
  * **`venus`** `[number]`: number of venus djinni.
  * **`mercury`** `[number]`: number of mercury djinni.
  * **`mars`** `[number]`: number of mars djinni.
  * **`jupiter`** `[number]`: number of jupiter djinni.