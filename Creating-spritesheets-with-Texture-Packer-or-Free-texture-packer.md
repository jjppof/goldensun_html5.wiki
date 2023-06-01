You can use Atrius [Golden Sun Editor](https://drive.google.com/file/d/1NafC8KpM1VJ21o6IqRg3WrpU4ur7NwbN/view?usp=sharing) to export sprites or create your own ones to build a spritesheet that Phaser understands using [Texture Packer](https://www.codeandweb.com/texturepacker) or [Free texture packer](http://free-tex-packer.com/). Free texture packer also has an [online version](https://free-tex-packer.com/app/).

## Folder organization to generate the sheet
The spritesheets must be created per action (one spritesheet for walk action, another one for dash, idle and so on). The frames must be organized like below. Example for `felix/idle/down/03.png` frame:

Folder structure:
- `[sprite name (ex.: felix)]`:
  - `[action type (ex.: idle)]`
    - `[animation name (ex.: down)]`
      - `[files: frame_index.ext (ex.: 03.png)]`.

The frame files always have to be a number with two digits.

You'll probably drag and drop the action directory into the texture packer app and export the spritesheet files.

[[assets/sprites_tutorial/texture_packer.gif]]

## Texture Packer configs
- Use *Phaser (JSONHash)* as *Data Format*.
- Check *Trim sprite names*. (Advanced settings)
- Check *Prepend folder names*. (Advanced settings)
- Move the action folder into the Texture Packer.
- Save your spritesheet.

## Free texture packer configs
- Use *JSON (hash)* as *Format*.
- Check *Remove file ext*.
- Check *Prepend folder names*.
- Click on *Add folder* button to select the action folder and load content into Free texture packer.
- Save your spritesheet.

## Saving a sprite with Golden Sun Editor:

- Load our GS ROM and go to `Sprites` section:

[[assets/sprites_tutorial/sprites_section.png]]

- Click on a spritesheet on the left, then double-click on a specific sprite on the right:

[[assets/sprites_tutorial/choose_sprite.png]]

- In the new window, click on `Options`, then on `Save sprite as image`:

[[assets/sprites_tutorial/save.png]]


