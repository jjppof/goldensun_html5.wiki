## Adding NPCs to the map

This tutorial will show how to add NPCs to a map in GSHTML5.

### Registering an NPC in the engine

In order to add an NPC to the map, first, this NPC needs to be registered in the engine. This can be done by adding its basic info in the [`assets/dbs/npc_db.json`](https://github.com/jjppof/goldensun_html5/blob/master/assets/dbs/npc_db.json) file. This file contains an array of objects, each object represents an NPC. So in order to register an NPC, just adding one more object to this array with NPC info is enough.

The info passed to this object will be common for each instance of this NPC you'll create in the maps you want to add it. So keep in mind that registering an NPC in this file doesn't mean you'll add an NPC somewhere, here you're just registering the NPC and setting its common settings that all instances will have by default. In this file, you'll set settings like spritesheet data, walk speed, collision body radius, sprite anchor point, voice sfx, key name, etc. The full list of these options can be found [here](https://github.com/jjppof/goldensun_html5/wiki/NPCs-%28DB%29).

Example for Alex:

```json
[
  {
    "key_name": "alex",
    "anchor_y": 0.8,
    "initial_action": "idle",
    "collision_body_bevel": 3,
    "interaction_pattern": "tik_tak_toe",
    "body_radius": 7.0,
    "walk_speed": 60,
    "voice_key": "adult_male_1",
    "actions": {
      "idle": {
        "frame_rate": [[0.2, 6, 0.3, 2, 0.4, 1, 1]],
        "animations": [
          "down",
          "up",
          "left",
          "right",
          "up_left",
          "up_right",
          "down_left",
          "down_right"
        ],
        "frames_count": 7,
        "initial_animation": "down",
        "spritesheet": {
          "image": "assets/images/spritesheets/npc/alex_idle.png",
          "json": "assets/images/spritesheets/npc/alex_idle.json"
        },
        "loop": true
      },
      "walk": {
        "frame_rate": 7,
        "animations": [
          "down",
          "up",
          "left",
          "right",
          "up_left",
          "up_right",
          "down_left",
          "down_right"
        ],
        "frames_count": 6,
        "initial_animation": "down",
        "spritesheet": {
          "image": "assets/images/spritesheets/npc/alex_walk.png",
          "json": "assets/images/spritesheets/npc/alex_walk.json"
        },
        "loop": true
      }
    }
  }
]
```

So any time we add an Alex NPC in a map, by default, this NPC will have the above settings.

### Instantiating an NPC

Now that you registered the NPC, it's time to add it to a map. In order to do so, you need to open the map file you want to add the NPC on Tiled. Once you opened it, click on `Map > Map Properties...` (steps 1 and 2), then add a new map property (step 3) of type `string` (step 4) with the following key name: `npc/alex` (Step 5). The engine will know that this property is to create an NPC because its key name starts with `npc/`. Press OK to confirm (step 6).

[[assets/npc_tutorial/create_map_prop.png]]

#### Setting NPC instance unique properties

We'll now set the value of the `npc/alex` property. It expects a json object containing the unique properties of this NPC you're adding to this map, like position in map, interaction message, animation, etc. The full list of these options can be found [here](https://github.com/jjppof/goldensun_html5/wiki/NPCs-%28Map%29). For this NPC, we'll only add the following:

```json
{
  "key_name": "alex",
  "x": 6,
  "y": 6,
  "movement_type": "idle",
  "message": "This the NPC tutorial!",
  "animation": "down",
  "base_collision_layer": 2
}
```

The result:

[[assets/npc_tutorial/talking_to_alex.png]]

### Random walk

The NPC can also perform a random walk. For this, you just need to add the following properties:

```json
{
  "key_name": "alex",
  "x": 6,
  "y": 6,
  "message": "This the NPC tutorial!",
  "animation": "down",
  "base_collision_layer": 2,
  "movement_type": "random",
  "max_distance": 16,
  "step_duration": 10,
  "wait_duration": 90,
  "base_step": 4,
  "step_max_variation": 2
}
```

The result:

[[assets/npc_tutorial/random_walk.gif]]