# workadventure-resources
Cosmetic options for self-hosted [workadventure]([url](https://github.com/PhilienTaylor/Workadventure-workadventure/)). Credit listed below; if none is given, the asset is made by me.

# Howto
As per [#6068](https://github.com/workadventure/workadventure/issues/6068)
1. Upload to `play/public/resources/customization/character_xxx/filename.png`
2. Edit `play/src/pusher/data/woka.json` or create a copy that holds only your custom entries
3. Edit `docker_compose.yaml` and add the file to the `volumes` block:
```yaml
    volumes:
       # this line is already there
      - .:/usr/src/app
      # only if you copied woka.json rather than editing the original
      - ./custom-woka.json:/usr/src/play/src/pusher/data/woka.json
      # one entry per asset
      - ./custom-assets/character_your_custom_eyes.png:/usr/src/play/public/resources/customization/character_xxx/filename.png 
```
4. Done, no restart necessary

# Credit
- `character_eyesX__color`: recolor of original eyes 
