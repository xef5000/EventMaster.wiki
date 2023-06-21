The files on this page are organized by importance. The most important, the config, is first. The less important files will be at the end. You should still never delete a file you deem "unecessary".

# Config
Here is the current default config
```yaml
prefix: "&7[&6EventMaster&7]"

# *   --
# *   Meteorite Event
# *   --

meteorite-hologram-text: "&dMétéorite"
meteorite-block: OBSIDIAN
meteorite-hologram: true
meteorite-lightning: true
meteorite-shockwave: true
meteorite-fall: true

meteorite-lists: # List of all lists of meteorites
  ExampleList: # Name must correspond to json file
    meteorite-hologram-text: "&dMeteorite from example list"
    meteorite-block: OBSIDIAN
    meteorite-hologram: true
    meteorite-lightning: false
    meteorite-shockwave: true
    meteorite-fall: true
    percent-land: 85 # What's the chance for a meteorite to land during an event at every spot
    schedule: true # Should be on scheduler?
    schedule-delay: 5 # Delay, in MINUTES, between each event
    loot:
      # - percent:amt:item
      # EXAMPLE 10:1-2:DIAMOND_ORE
      # 10% of getting diamond ore that will come in a random stack between 1 and 2
      - 10:1-2:DIAMOND_ORE
      - 75:10-16:DIRT
```

## General

| **Tag**  | **Explanation**                              |
|----------|----------------------------------------------|
| `prefix` | Used before every message sent by the plugin |

## Events

### Meteorite

| **Tag**                   | **Explanation**                                                                   |
|---------------------------|-----------------------------------------------------------------------------------|
| `meteorite-hologram-text` | The hologram's text of meteorites. `meteorite-hologram` must be true              |
| `meteorite-block`         | The meteorite's block                                                             |
| `meteorite-hologram`      | Boolean: should meteorites display the hologram?                                  |
| `meteorite-lightning`     | Boolean: should meteorites make a lightning when it crashes?                      |
| `meteorite-shockwave`     | Boolean: should meteorites make a shockwave when it crashes?                      |
| `meteorite-fall`          | Boolean: should there be a falling animation for meteorites?                      |
| `percent-land`            | Percentage chance that meteorites crash at every given location <br> of the list. |
| `schedule`                | Boolean: should the list be on a schedule? If yes, also add `schedule-delay`      |
| `schedule-delay`          | Time in **minute** between each scheduled event                                   |

# Lang.yml
The lang.yml file is a file that lets you edit various messages sent by the plugin. If you want to change the prefix, please refer to the config.

I will not explain what each of them do as they are pretty self-explanatory. Instead I will give a list of placeholders available to you.

|**Field**|**Placeholders**|
|-|-|
|`meteorite-event-admin`|`%x` - x coord, `%y` - y coord, `%z` - z coord|
|`meteorite-event-list`|`%list` - name of associated list|
|`meteorite-claim`|`%list` - name of associated list|

# Lists folder
The `lists` folder contains every single list you create for the meteorite event. If you delete it, you loose every file that comes with it. By default you have the `ExampleList.json` file in it. You are free and even encouraged to delete it.

Here is how it should be:
```json
[[-90,63,1],{"world":"world"},[-120,65,18],[-94,65,11]]
```
The `{"world":"world"}` gives the world of the list. It may not be at the very beginning, but it should be pretty close to it.
All coordinates are stored in JsonArrays. You can obviously manually add coordinates to that list. The coordinates are where the meteorites will fall, on the exact block.

# Data.json
This file is dedicated to the meteorite event. It stores persistent values so that meteorites can persist through restarts of the server. I highly encourage you to NOT TOUCH IT.

# Holograms.ser
This file contains the encrypted information about holograms in the server associated with the plugin. It is VERY important that you do not edit it or delete it as it would certainly cause problems.
