> Updated for version 1.5.0

### ⚠️ Update in progress

# Konquest Commands
Below are all commands and their usage for Konquest. Every command begins with "/k". Arguments enclosed in “[ ]” are optional; “( )” are user-provided, and no surrounding characters are literal. The bar character “|” means “OR”. Arguments are separated by spaces.

## Console Commands
These commands can only be used in the server console command line. Console commands do not have a forward slash "/".

### Reload
Reloads plugin configuration files and updates the plugin with their current settings. **NEVER use the "/reload" command!** Uses:
* **k reload**

### Save
Saves all plugin data files. Uses:
* **k save**

### Version
Displays version information about Konquest. Uses:
* **k version**

## Player Commands
All commands can begin with "/k" or "/konquest".

### Konquest
Displays an inventory GUI menu for every command, and a page with tips about Konquest. Uses:
* **/k**
* **/konquest**

### Border
Toggle border particles on or off. Uses:
* **/k border [on|off]**

### Chat
Switch between global and Kingdom-only chat. While in Kingdom-only chat mode, your chat messages can only be seen by your fellow kingdom members. Kingdom chat is formatted in italics. Uses:
* **/k chat [global|kingdom]**

### Claim
Claim a chunk for the adjacent Town. Use no arguments to claim only the chunk in which the player’s standing. Use "/k claim radius (value)" to claim a region of chunks centered around the player. Use "/k claim auto" to claim chunks as you move through the wild. Uses:
* **/k claim [radius|auto] [(value)]**

### Favor
Display your current amount of Favor. The server economy's currency is referred to as Favor by Konquest. Also displays the various costs of Konquest commands. Uses:
* **/k favor**

### Fly
Enables flight. You must be in survival mode, and inside friendly territory. If you leave your kingdom land, the flying will be disabled and you will be teleported to the ground. Uses:
* **/k fly**

### Help
Prints all commands, arguments and descriptions into chat. Specify a command name to get more detailed usage information. Uses:
* **/k help [(page)]** - Display general command help.
* **/k help (command) [(page)]** - Display detailed help for a specific command.

### Info
Display info about different things. Use no argument for info on your own Kingdom. Else provide the category of info and the name of the target. Uses:
* **/k info [player|kingdom|capital|town|sanctuary|ruin] [(name)]**

### Kingdom
Create, join, or manage a kingdom. Uses:
* **/k kingdom [menu]** - Opens the kingdom GUI menu for managing a kingdom, with the same options as the below commands.
* **/k kingdom create (template) (name)** - Create a new kingdom using a monument template.
* **/k kingdom join (kingdom)** - Request to join another kingdom.
* **/k kingdom invites** - View pending invitations for you to join other kingdoms.
* **/k kingdom exile** - Leave your current kingdom to become a barbarian.
* **/k kingdom templates** - Lists all monument templates in a GUI menu.
* **/k kingdom manage ...** - Manage your kingdom as an officer or master. See details below.
  * **/k kingdom manage disband** - Delete your kingdom (master only).
  * **/k kingdom manage destroy (town)** - Delete a town in your kingdom (master only).
  * **/k kingdom manage rename (name)** - Give your kingdom a new name (master only).
  * **/k kingdom manage webcolor [(color)]** - Show the current color used on web maps, or set a new color (master only).
  * **/k kingdom manage template [(name)]** - Show the current monument template, or set a new one (master only).
  * **/k kingdom manage access open|closed** - Set join access to open (anyone can join) or closed (invites required) (master only).
  * **/k kingdom manage diplomacy (kingdom) [(relation)]** - Show the current diplomacy relationship with another kingdom, or request a new one (officer or master).
  * **/k kingdom manage requests [player] accept|deny** - Show all player requests to join, or accept/deny a specific player's request (officer or master).
  * **/k kingdom manage member invite|kick|promote|demote|master (player)** - Manage kingdom members by inviting players to join, kicking members from the kingdom, promoting or demoting officers, or giving kingdom master to another member (officer or master).

### List
List all occurrences of a given category. Uses:
* **/k list [kingdom|town|camp|sanctuary|ruin|template] [(page)]**

### Map
Display a map in chat of chunks surrounding the player. Use no arguments to display a map of 9x9 chunks. Use "/k map far" to display a map of 19x19 chunks. Use "/k map auto" to display a 9x9 map every time you enter a new chunk (toggle on/off). Uses:
* **/k map [far|auto]**

### Prefix
Apply prefix titles to the in-chat player name, unlocked from different stat levels. Opens a GUI menu to select from unlocked prefix titles, or choose to disable your prefix. Uses:
* **/k prefix [menu]** - Opens the Prefix GUI menu to choose or disable a prefix title.
* **/k prefix clear** - Disables your prefix title.
* **/k prefix set (title)** - Choose a new unlocked prefix title.

### Quest
Display the tutorial quest log book. Uses:
* **/k quest**

### Score
Displays an inventory GUI menu with pages detailing the player's Kingdom score, player score, stats and Kingdom leaderboard. Use no arguments to display the score menu for yourself. Use "/k score all" to print a summary of all Kingdom scores in chat. Uses:
* **/k score [all]** - Display a summary of all Kingdom scores in chat
* **/k score (player)** - Show the Score GUI menu of a specific player.

### Settle
Settle a new Town with the given name. Spawns the Kingdom's Monument Template in the chunk where the player is located. Uses:
* **/k settle (name)**

### Spy
Generate an unexplored map centered on the nearest enemy Town. This may cost Favor. Uses:
* **/k spy**

### Stats
Display the player's own stats book. The pages detail each stat and stat category, with unlocked prefix titles and progression towards the next title to unlock. Uses:
* **/k stats**

### Town
Manages towns/capitals which the player has access to. Also lets players join and leave towns as residents. Uses:
* **/k town [menu]** - Opens the general town menu, where you can join towns, leave towns, respond to town invites, list all towns, and open town management menus.
* **/k town invites** - List towns that have invited you to join as a resident.
* **/k town requests** - List towns that you can manage which have requests by other players to join them.
* **/k town join (town)** - Request to join a town as a resident.
* **/k town leave (town)** - Leave a town and stop being a resident.
* **/k town lord (town)** - Claim lordship of an abandoned town.
* **/k town manage (town) ...** - Manage a town as a lord or knight, see details below.
  * **/k town manage (town) [menu]** - Opens the town management menu for a specific town that you have access to.
  * **/k town manage (town) plots** - Opens the town plots menu to manage plots for town residents.
  * **/k town manage (town) destroy** - Deletes the town and all land claims.
  * **/k town manage (town) rename (name)** - Gives the town a new name. Cannot rename the capital.
  * **/k town manage (town) upgrade [(name)]** - Display available town upgrades, or apply new upgrades by name.
  * **/k town manage (town) shield [(name)]** - Display the current remaining shield time, or apply new shields.
  * **/k town manage (town) armor [(name)]** - Display the current remaining armor blocks, or apply new armor.
  * **/k town manage (town) specialize [(name)]** - Display the current trade specialization, or apply a new specialization.
  * **/k town manage (town) option (name) [true|false]** - Show the current value of a town option, or set a new value.
  * **/k town manage (town) requests [(player)] accept|deny** - Show player join requests, or accept/deny a specific player's request to join the town.
  * **/k town manage (town) resident invite|kick|promote|demote|lord (player)** - Manage town residents by inviting new players, kicking existing residents, promoting/demoting town knights, and giving town lord to another resident.

### Travel
Teleport to the given Town, Kingdom Capital, Sanctuary, or your own Kingdom's capital, or to your bed respawn home, or to your Barbarian Camp, or to a random Wild location near the center of the world. Uses:
* **/k travel town (name)** - Travel to a town's monument.
* **/k travel kingdom (name)** - Travel to a kingdom's capital monument.
* **/k travel sanctuary (name)** - Travel to a sanctuary.
* **/k travel capital|home|camp|wild** - Travel to your own capital, your bed respawn location, your barbarian camp, or a random wild location.

### Unclaim
Unclaim a chunk for the current Town. Use no arguments to unclaim only the chunk in which the player’s standing. Use "/k unclaim radius (value)" to unclaim a region of chunks centered around the player. Use "/k unclaim auto" to unclaim chunks as you move through the town. Only town lords can use this command on their own towns. Uses:
* **/k unclaim [radius|auto] [(value)]**

## Admin Commands
All admin commands can begin with "/k admin" or "/konquest admin".

### Admin Bypass
Toggle admin bypass mode on/off, which allows the player to ignore certain plugin protections like block edits in protected territories. Uses:
* **/k admin bypass**

### Admin Camp
Create a new Barbarian Camp for the given player at your location, or destroy the current camp of the given player. Uses:
* **/k admin camp create|remove (player)**

### Admin Capture
Force the given town to be captured by the given kingdom, just like if a player destroyed the monument critical blocks. Uses:
* **/k admin capture (town) (kingdom)**

### Admin Claim
Claim a chunk for the adjacent Town or Capital. Ignores Favor checks. Use no arguments to claim only the chunk in which the player’s standing. Use "/k admin claim radius (value)" to claim a region of chunks centered around the player. Use "/k admin claim auto" to claim chunks as you move through the wild. Use "/k admin claim undo" to remove the claimed land for the previous claim command, up to 10 times. Uses:
* **/k admin claim [radius|auto|undo] [(value)]**

### Admin Flag
Manage property flags of various territories or kingdoms. See the [property flags page](https://github.com/Rumsfield/konquest/wiki/Properties) for details. Uses:
* **/k admin flag set kingdom|capital|town|sanctuary|ruin (name) (property) true|false** - Sets a new value for the given property flag for the given territory/kingdom.
* **/k admin flag show kingdom|capital|town|sanctuary|ruin (name) [(property)]** - Displays all property flags, or the given property flag, of the specified territory/kingdom.
* **/k admin flag reset kingdom|capital|town|sanctuary|ruin (name)** - Resets the given property flag of the specified territory/kingdom to the default value defined in properties.yml.
* **/k admin flag resetall kingdom|capital|town|sanctuary|ruin** - Resets the given property flag of all territories/kingdoms to the default value defined in properties.yml.

### Admin Help
Prints all admin commands, arguments and descriptions into chat. Specify a command name to get more detailed usage information. Uses:
* **/k admin help [(page)]** - Display general command help.
* **/k admin help (command) [(page)]** - Display detailed help for a specific command.

### ⚠️ Updating Work In Progress...

### **/k admin kingdom menu|create|destroy|add|kick|rename|admin|webcolor (kingdom) [(name)]**
Manage any kingdom, similar to the regular command "/k kingdom".
* **/k admin kingdom menu (kingdom)**: Opens the kingdom management menu, identical to the regular command
* **/k admin kingdom create (kingdom) (template)**: Create a new Admin Kingdom using a monument template
* **/k admin kingdom destroy (kingdom)**: Removes the kingdom and all towns that belong to it
* **/k admin kingdom add (player)**: Forces a player to join a kingdom
* **/k admin kingdom kick (player)**: Removes a player from a kingdom
* **/k admin kingdom rename (name)**: Changes the name of a kingdom
* **/k admin kingdom admin (kingdom)**: Switches a kingdom between being an Admin Kingdom and a regular kingdom
* **/k admin kingdom webcolor (color)**: Display current web map color when color is omitted, set new color when provided.

### **/k admin monument create|remove|reset|show|status (name) [(cost)]**
Manage monument templates inside of Sanctuary territories.
* **/k admin monument create (name) (cost)**: Begins the process to create a new monument template using the given name and cost
* **/k admin monument remove (name)**: Removes the given monument template by name
* **/k admin monument reset (name) (cost)**: Resets the given monument template without removing it, allowing you to re-define the cost and region corners
* **/k admin monument show (name)**: Outlines an existing monument template in green particles for a limited duration of time
* **/k admin monument status (name)**: Prints details in chat about the given monument template

### **/k admin reload**
Reloads plugin configuration files and updates the plugin with their current settings.

### **/k admin ruin create|remove|rename|reset|criticals|spawns [(ruin)] [(name)]**
Manage Ruin territories in any world. Create, remove, rename or reset Ruins by name, or set the Critical and Spawn block locations within a specific Ruin. Resetting a Ruin will re-generate all critical blocks, re-spawn all Ruin Golems, and makes it ready to be captured.

### **/k admin sanctuary create|remove|rename (sanctuary) [(name)]**
Manage Sanctuary territories in any world. Create, remove or rename Sanctuaries by name.

### **/k admin save**
Save all Kingdom and player data to file.

### **/k admin settravel**
Set the travel teleport location for the currently occupied territory to the player’s current location.

### **/k admin stat (player) (stat) show|set|add|clear [(value)]**
Manage an individual player's stats. Specify a player name and stat name, and then either show its current value, set it to a new value, add onto its current value, or clear it to 0.

### **/k admin town create|destroy|add|kick|lord|knight|rename|upgrade|shield|armor|plots|options|specialize (town) [(name)] [(arg)]**
Manage any town using sub-commands.
* **/k admin town create (town)**: Creates a new town at the players location without a lord
* **/k admin town destroy (town)**: Removes a town and its monument from the world
* **/k admin town add (town) (player)**: Forces a player to join the given town as a resident
* **/k admin town kick (town) (player)**: Kicks a player from the given town
* **/k admin town lord (town) (player)**: Forces a player to become the lord of the given town
* **/k admin town knight (town) (player)**: Switches a player between being a knight or a resident of the given town
* **/k admin town rename (town) (name)**: Renames a town to a new name
* **/k admin town upgrade (town) (upgrade) (level)**: Sets a town's upgrade level, setting level to 0 effectively disables the upgrade
* **/k admin town shield (town) clear|set|add (amount)**: Clear all shields, set a shield time amount, or add a shield time amount to a town
* **/k admin town armor (town) clear|set|add (amount)**: Clear all armor, set an armor block amount, or add an armor block amount to a town
* **/k admin town plots (town)**: Open the town plot menu to manage plots
* **/k admin town options (town)**: Open the town options menu to manage options
* **/k admin town specialize(town)**: Open the town specialization menu to select a villager profession specialization

### **/k admin travel (name)**
Teleport to the given territory. Ignores Favor cost and allows travel to enemy Towns. May require admin bypass mode.

### **/k admin unclaim [radius|auto] [(radius)]**
Unclaim a chunk for the nearest territory. Use no arguments to unclaim only the chunk in which the player’s standing. Use "/k admin unclaim radius (value)" to unclaim a region of chunks centered around the player. Use "/k admin unclaim auto" to unclaim chunks as you move.
