**TODO:** Add explanation for other files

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
