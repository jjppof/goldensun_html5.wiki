## Details on Interactable Objects

This tutorial will cover details regarding available interactable objects in the engine and how to properly config them.

### Pushable

Pushable interactable objects are the ones that can be pushed by the hero or targeted by Move psynergy.\
In order to make an interactable object pushable, you need to set the property `"pushable"` to `true` in the `interactable_objects_db.json` file.

![image](https://github.com/jjppof/goldensun_html5/assets/7890647/ebb359df-95f9-4abd-98c5-aded86fcee21)

When adding a pushable interactable object to the map, you need to delimit the area where it can be pushed. You can do this by setting the `"allowed_tiles"` property that accepts a list of tile positions and/or a list of rectangular ranges, please check [this link](https://github.com/jjppof/goldensun_html5/wiki/Interactable-objects-%28Map%29) to see how to use this property.

![image](https://github.com/jjppof/goldensun_html5/assets/7890647/1b4d0899-53d5-4a05-80b3-349b03b5da00)

Pushables can also be docked when reaching certain position at a given collision layer. You can set this key position on `"dock_tile_position"` property, please check [this link](https://github.com/jjppof/goldensun_html5/wiki/Interactable-objects-%28Map%29) to see how to use this property.

Pushables can also be dropped to a lower collision layer or even into the water. For this, you need to set the `"object_drop_tiles"` property. On this property, you need to specify a list of positions that when this interactable object reaches this position, it will fall on a given `y` destination position and collision layer. Please check [this link](https://github.com/jjppof/goldensun_html5/wiki/Interactable-objects-%28Map%29) to see how to use this property. You may want to also spread some dust when the pillar hits the ground by enabling its animation.

![image](https://github.com/jjppof/goldensun_html5/assets/7890647/3650d7b4-a174-46e7-83ca-6ad0f144baf1)

You can always fire Game Events after the hero pushes a pushable interactable object, for this, you need to set a list of events on `"after_push_events"` property, please check [this link](https://github.com/jjppof/goldensun_html5/wiki/Interactable-objects-%28Map%29) to see how to use this property.


