You can use Atrius [Golden Sun Editor](http://forum.goldensunhacking.net/index.php?action=downloads;sa=view;down=124) to export sprites or create your own ones to build a spritesheet that Phaser understands using [Texture Packer](https://www.codeandweb.com/texturepacker). Use the config below.

## Texture Packer configs
- Use *Phaser (JSONHash)* as *Data Format*.
- Check *Trim sprite names*. (Advanced settings)
- Check *Prepend folder names*. (Advanced settings)
- Folder organization to generate the sheet (ex.: `felix/idle/down/03.png`):
  - `[sprite name (ex.: felix)]`:
    - `[action type (ex.: idle)]`
      - `[direction (ex.: down)]`
        - `[files: frame_index.ext (ex.: 03.png)]`.
- Move the action folder into the Texture Packer.
- The sheets are per action.
- Frames index must start from zero.