This tutorial will show how to build in GSHTML5 engine the Plasma psynergy battle animation without programming skills. For a complete reference of all battle animation resources, check [[Battle animations]] page.

### Creating the spritesheet

You first need to create your spritesheet for plasma lighting images. You can use Texture Packer for this:

#### Image:

<img width="50" height="228" alt="image" src="https://github.com/user-attachments/assets/98e275f7-07db-4633-9850-8ef07ed8cb81" />

#### JSON:

You can set whatever the names of the frames you want. But frames index should always have zero pad 3.

```json
{"frames": {

"cast/000":
{
	"frame": {"x":1,"y":1,"w":48,"h":112},
	"rotated": false,
	"trimmed": false,
	"spriteSourceSize": {"x":0,"y":0,"w":48,"h":112},
	"sourceSize": {"w":48,"h":112}
},
"cast/001":
{
	"frame": {"x":1,"y":115,"w":48,"h":112},
	"rotated": false,
	"trimmed": false,
	"spriteSourceSize": {"x":0,"y":0,"w":48,"h":112},
	"sourceSize": {"w":48,"h":112}
}}
}

```

Save both under the below path.

- assets\images\abilities_animations\plasma.json
- assets\images\abilities_animations\plasma.png

The name of the files must be the ability key name plus the extension.\
If you have multiple animations, you need to pack all of them in a single spritesheet.

### Initializing the animation recipe and starting in battle animation tester mode

The animation recipe is a JSON file that should follow this name pattern: `<ability key name>_db.json`. Then, you need to save it in the below area:

- assets\dbs\abilities_animations\plasma_db.json

We can initialize this recipe like this:

```json
{
  "key_name": "plasma",
  "cast_type": "psynergy_cast",
  "wait_for_cast_animation": false
}
```

We need to specify the animation key name by setting it at `key_name` property.\
When warriors are casting abilities, they generally play specific types of casting animation before it. You define it at `cast_type`. For psynergy ability types, we want to set `"psynergy_cast"`. For this recipe animation, you can check it [here](https://github.com/jjppof/goldensun_html5/blob/master/assets/dbs/common_abilities_animations/psynergy_cast_db.json). The property `wait_for_cast_animation` will tell if we want to wait for this cast animation to finish before starting Plasma. In our case, we don't want it.

This is enough to start the engine in the battle animation tester mode. In order to do this, set `start_battle_tester_on_init` to true in [init.json](https://github.com/jjppof/goldensun_html5/blob/master/assets/init.json) and then start the engine.\
The engine will start in battle mode with an editor on the right side. Paste the plasma_db.json recipe there, we'll modify this JSON on the fly and test while we add features in the recipe. In order to fire the animation to aim at one target, press O; multiple targets, press P. Please notice that changes in this editor won't reflect in plasma_db.json, you need to copy the content and paste in the original file to save it.