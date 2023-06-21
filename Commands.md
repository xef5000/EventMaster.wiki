# Commands
Commands are powerful ressources to managing the plugin.

# Main command `/eventmaster`

- `/eventmaster help` Displays the help menu
- `/eventmaster event` Main command for managing events
- `/eventmaster reload` Reloads the `lang.yml` and `config.yml` files

### Event - Meteorite `/eventmaster event meteorite`
The meteorite event can send meteorites in specefied places for players to claim and get rewards. 
Let's take a look at the key concepts

#### Admin Event
Admin events are when an admin spawns a meteorite at a designated location.

_Commands:_
- `/eventmaster event meteorite admin` Start an admin event at the block you are looking at
- `/eventmaster event meteorite admin <list>` Start an admin event at the block you are looking at. It will copy the attributes (except percent) of given list


#### Lists
Lists are a key concept that allows you to create groups of spots where meteorite would land.

_Commands:_
- `/eventmaster event meteorite createlist <name>` Create a list
- `/eventmaster event meteorite list <name> add` Add a coordinate to the list. This will add the block above you are looking at to the list
- `/eventmaster event meteorite list <name> delete` Permanently DELETE the list. This cannot be undone
- `/eventmaster event meteorite list <name> remove` Remove a coordinate from the list from where you are looking at. Works the same as the add command
- _(BETA)_ `/eventmaster event meteorite list <name> edit` Enter edit mode for that list. Must redo the command to exit it
- `/eventmaster event meteorite list <name> start` Gives the list of all existing lists
- `/eventmaster event meteorite lists` Gives the list of all existing lists

