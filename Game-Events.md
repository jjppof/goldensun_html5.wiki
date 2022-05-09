Game Event is a type of event that controls the flow of the game. This class of events can interact and manipulate storage values, chars, interactable objects, start dialogs, get djinn and summons, control audio, set chests, create particles, generic sprites, and many more features. Game Events can be fired from Tile Events, NPC or Interactable Objects interaction, map changes, or other game events.

Example of a `"emoticon"` event followed by a `"dialog"` event:

```json
{
    "type": "emoticon",
    "emoticon": "unhappy",
    "finish_events": [{
        "type": "dialog",
        "dialog_info" : {
            "text": "Now I'm tired... Call me another day so I can teach you Warp."
        }
    }]
}
```

A Game Event always has to have the `"type"` property set to specify which type of event the engine is dealing with. Also, optionally, you can set the `"key_name"` property to give the event you're creating a unique name, so you can identify this event by this key name.