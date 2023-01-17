## Adding Interactable Objects to the map

This tutorial will show how to add Interactable Objects to a map in GSHTML5.

### Registering an Interactable Object in the engine

In order to add an Interactable Object (IO) to the map, first, this IO needs to be registered in the engine. This can be done by adding its basic info in the [`assets/dbs/interactable_objects_db.json`](https://github.com/jjppof/goldensun_html5/blob/master/assets/dbs/interactable_objects_db.json) file. This file contains an array of objects, each object represents an IO. So in order to register an IO, just adding one more object to this array with its info is enough.

The info passed to this object will be common for each instance of this IO you'll create in the maps you want to add it. So keep in mind that registering an IO in this file doesn't mean you'll add an IO somewhere, here you're just registering the IO and setting its common settings that all instances will have by default. In this file, you'll set settings like spritesheet data, psynergy interaction data, collision body radius, sprite anchor point, key name, etc. The full list of these options can be found [here](https://github.com/jjppof/goldensun_html5/wiki/Interactable-objects-%28DB%29).