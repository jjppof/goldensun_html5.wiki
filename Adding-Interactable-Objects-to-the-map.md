## Adding Interactable Objects to the map

This tutorial will show how to add Interactable Objects to a map in GSHTML5. Please notice that most of the necessary Interactable Objects are already defined in the main demo of this engine. So just copying and pasting them (or using the same database file) should be enough.

### Registering an Interactable Object in the engine

In order to add an Interactable Object (IO) to the map, first, this IO needs to be registered in the engine. This can be done by adding its basic info in the [`assets/dbs/interactable_objects_db.json`](https://github.com/jjppof/goldensun_html5/blob/master/assets/dbs/interactable_objects_db.json) file. This file contains an array of objects, each object represents an IO. So in order to register an IO, just adding one more object to this array with its info is enough.

The info passed to this object will be common for each instance of this IO you'll create in the maps you want to add it. So keep in mind that registering an IO in this file doesn't mean you'll add an IO somewhere, here you're just registering the IO and setting its common settings that all instances will have by default. In this file, you'll set settings like spritesheet data, psynergy interaction data, collision body radius, sprite anchor point, key name, etc. The full list of these options can be found [here](https://github.com/jjppof/goldensun_html5/wiki/Interactable-objects-%28DB%29).

Example of a standard pushable pillar:

```json
{
  "key_name": "push_pillar",
  "anchor_x": 0.5,
  "anchor_y": 0.8,
  "body_radius": 7.0,
  "psynergies_info": {
    "move": {
      "interaction_type": "infinite"
    },
    "whirlwind": {
      "interaction_type": "once"
    }
  },
  "pushable": true,
  "collision_body_bevel": 3,
  "events": [
    {
      "type": "jump",
      "active": true,
      "x_shift": 0,
      "y_shift": -2
    }
  ],
  "initial_action": "push_pillar",
  "actions": {
    "push_pillar": {
      "frame_rate": [1, 1, 1, 12, 10],
      "animations": [
        "column",
        "pillar",
        "wooden_box",
        "pillar_fall_into_water",
        "pillar_in_the_water"
      ],
      "frames_count": [1, 1, 1, 4, 4],
      "loop": [false, false, false, false, true],
      "initial_animation": "pillar",
      "spritesheet": {
        "image": "assets/images/interactable_objects/push_pillars.png",
        "json": "assets/images/interactable_objects/push_pillars.json"
      }
    }
  }
}
```

So any time we add a pushable pillar IO in a map, by default, this IO will have the above settings.

Please notice that here is where you define the spritesheets of this IO and how these sprites will be animated. The `"actions"` property will hold each action/state available for this IO, in the case of push pillar in this example, we set only `"push_pillar"`. Each action will have its own spritesheet files containing all the available animations, that are defined by `"animations"` property. The engine allows you to control whether those animations will loop or not, how long each frame will last, etc. Please also notice that IOs can be accompanied by Tile Events in `"events"` property, in the case of a push pillar, it will have a `"jump"` event on top of it. You can find full details on these properties [here](https://github.com/jjppof/goldensun_html5/wiki/Interactable-objects-%28DB%29).