# Commands
Commands are powerful ressources to managing the plugin.

# Main command `/eventmaster`

## Subcommands
- `/eventmaster help` Displays the help menu
- `/eventmaster event` Main command for managing events

### Event - Meteorite `/eventmaster event meteorite`
The meteorite event can send meteorites in specefied places for players to claim and get rewards. 
Let's take a look at the key concepts

**__Admin Event__**

Admin events are when an admin spawns a meteorite at a designated location.
To start one at the block you are looking at, you can use the following command

`/eventmaster event meteorite admin`

**__Lists__**

Lists are a key concept that allows you to create groups of spots where meteorite would land.
To create a list, you can use the following command

`/eventmaster event meteorite createlist <name>`

To add a coordinate to the list, you can use the following command. This will add the block above you are looking at to the list

`/eventmaster event meteorite list <name> add`

