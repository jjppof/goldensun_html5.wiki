## Creating a simple map

### Tiled setup

In order to create and manipulate maps, download and install [Tiled](https://www.mapeditor.org/download.html), it's free and open source.

After installing Tiled, make sure you installed [lib json1](https://github.com/mapeditor/tiled/issues/2058#issuecomment-458975579) plugin which allows saving maps in 1.1 version (gshtml5 only supports 1.1 version or lower). Go to `Edit > Preferences`, then click on plugin tab. After it, check the json1 plugin.

[[assets/map_tutorial/preferences_location.png]]

[[assets/map_tutorial/plugins.png]]

### Creating a new map

In order to create a new map, click on `File > New > New Map...`:

[[assets/map_tutorial/file_new_map.png]]

Set the size of the map and the size of the tile:

[[assets/map_tutorial/map_size.png]]

Click on `Save As...`, choose a location to save the map, and make sure you selected `JSON map files [Tiled 1.1] (*.json)` as the file format.

[[assets/map_tutorial/save_map.png]]

### Tileset setup

Click on `New Tileset...`

[[assets/map_tutorial/new_tileset.png]]

In the `New Tileset` window, browse for your tileset image, choose the correct tile size and make sure you checked `Embed in map`.

[[assets/map_tutorial/new_tileset_configs.png]]