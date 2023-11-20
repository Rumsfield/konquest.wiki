> Updated for version 1.2.0

# Konquest Commands
Below are all commands and their usage for Konquest. Every command begins with /k <command>. Arguments enclosed in “[ ]” are optional; “( )” are user-provided, and no surrounding characters are literal. The bar character “|” means “OR”. Arguments are separated by spaces.

## Console Commands
### **konquest reload**
Reloads plugin configuration files and updates the plugin with their current settings.

## Player Commands
### **/k**
Displays an inventory GUI menu for every command, and a page with tips about Konquest.

### **/k border**
Toggle border particles on or off.

### **/k chat**
Switch between global and Kingdom-only chat. While in Kingdom-only chat mode, your chat messages can only be seen by your fellow kingdom members. Kingdom chat is formatted in italics.

### **/k claim [radius|auto] [(value)]**
Claim a chunk for the adjacent Town. Use no arguments to claim only the chunk in which the player’s standing. Use "/k claim radius (value)" to claim a region of chunks centered around the player. Use "/k claim auto" to claim chunks as you move through the wild.

### **/k favor**
Display your current amount of Favor. Also displays the various costs of Konquest commands.

### **/k fly**
Enables flight. You must be in survival mode, and inside friendly territory. If you leave your kingdom land, the flying will be disabled and you will be teleported to the ground.

### **/k help [(page)]**
Prints all commands, arguments and descriptions into chat.

### **/k info [player|kingdom|capital|town|ruin|sanctuary <name>]**
Display info about different things. Use no argument for info on your own Kingdom. Else provide the category of info and the name of the target.

### **/k kingdom [menu|create|join|exile|invite|kick|rename|templates|webcolor] [(template)] [(name)]**
Manage a kingdom.
* **/k kingdom** or **/k kingdom menu**: Opens the kingdom management menu, where you can:
  * Join other kingdoms
  * Exile from your current kingdom to become a barbarian
  * Respond to invites to join other kingdoms
  * List all kingdoms in the server
  * Manage your kingdom's diplomatic relationships with other kingdoms (officers/master only)
  * Respond to player requests to join your kingdom (officers/master only)
  * Promote kingdom members to officers (master only)
  * Demote kingdom officers to members (master only)
  * Transfer kingdom master to another member (master only)
  * Change your kingdom to open (anyone can join) or closed (requires invite) (master only)
  * Change your kingdom's monument template (master only)
  * Disband your kingdom and remove all towns (master only)
* **/k kingdom create (template) (name)**: Create a new kingdom using a monument template
* **/k kingdom join (name)**: Request to join another kingdom
* **/k kingdom exile**: Leave your current kingdom to become a barbarian
* **/k kingdom invite (name)**: Invites a player to join your kingdom
* **/k kingdom kick (name)**: Removes a player from your kingdom
* **/k kingdom rename (name)**: Changes the name of your kingdom
* **/k kingdom templates**: Lists all monument templates in a GUI menu
* **/k kingdom webcolor (color)**: Display current web map color when color is omitted, set new color when provided.

### **/k list [kingdom|town|ruin|sanctuary] [(page)]**
List all territories of a given type.

### **/k map [far|auto]**
Display a map in chat of chunks surrounding the player. Use no arguments to display a map of 9x9 chunks. Use "/k map far" to display a map of 19x19 chunks. Use "/k map auto" to display a 9x9 map every time you enter a new chunk (toggle on/off).

### **/k prefix**
Apply prefix titles to the in-chat player name, unlocked from different stat levels. Opens a GUI menu to select from unlocked prefix titles, or choose to disable your prefix.

### **/k quest**
Display the tutorial quest log book.

### **/k score [(player)|all]**
Displays an inventory GUI menu with pages detailing the player's Kingdom score, player score, stats and Kingdom leaderboard. Use no arguments to display the score menu for yourself. Use "/k score all" to print a summary of all Kingdom scores in chat.

### **/k settle (name)**
Settle a new Town with the given name. Spawns the Kingdom's Monument Template in the chunk where the player is located.

### **/k spy**
Generate an unexplored map centered on the nearest enemy Town. This may cost Favor.

### **/k stats**
Display the player's own stats book. The pages detail each stat and stat category, with unlocked prefix titles and progression towards the next title to unlock.

### **/k town [(town)] [menu|join|leave|invite|kick|lord|rename] [(name)]**
Manages towns which the player has access to.
* **/k town**: Opens the general town membership menu, where you can:
  * Join other towns in your kingdom
  * Leave towns in your kingdom
  * Respond to invites to join towns in your kingdom
  * View your towns that have pending join requests from other players
  * List towns in your kingdom
* **/k town (town)** or **/k town (town) menu**: Opens the town management menu for a specific town that you have access to, where you can:
  * Respond to player requests to join your town (knights/lord only)
  * Manage town plots (knights/lord only)
  * Purchase Town Shields to protect your town for a limited time (knights/lord only)
  * Purchase Town Armor to protect your town for a limited number of block breaks (knights/lord only)
  * Promote town residents to knights (lord only)
  * Demote town knights to residents (lord only)
  * Transfer town lord to another resident (lord only)
  * Change town options (lord only)
    * Open - Make a Town open, where any Kingdom member may join
    * Plot - Allow residents to only build within plots
    * Friendly Redstone - Allow non-resident kingdom members to use redstone switches and doors
    * Enemy Redstone - Allow enemy kingdom members to use redstone switches and doors
  * Purchase Town Upgrades (lord only)
  * Purchase a Town Specialization to grant villager trade discounts for a single profession (lord only)
* **/k town (town) join**: Request to join a town in your kingdom.
* **/k town (town) leave**: Leave a town and stop being a resident.
* **/k town (town) invite (player)**: Invite a Kingdom member to become a Resident of the Town. The other player must accept. (knights/lord only)
* **/k town (town) kick (player)**: Kick a Resident from the Town. (knights/lord only)
* **/k town (town) lord**: Claim Lordship of a town if it is partially or fully abandoned.
* **/k town (town) rename (name)**: Changes the name of the Town. (lord only)

### **/k travel (town)|(kingdom)|(sanctuary)|capital|home|wild|camp**
Teleport to the given Town, Kingdom Capital, Sanctuary, or your own Kingdom's capital, or to your bed respawn home, or to your Barbarian Camp, or to a random Wild location near the center of the world.

### **/k unclaim [radius|auto] [(value)]**
Unclaim a chunk for the current Town. Use no arguments to unclaim only the chunk in which the player’s standing. Use "/k unclaim radius (value)" to unclaim a region of chunks centered around the player. Use "/k unclaim auto" to unclaim chunks as you move through the town. Only town lords can use this command on their own towns.

## Admin Commands
### **/k admin bypass**
Toggle admin bypass mode on/off, which allows the player to ignore certain plugin protections like block edits in capital territory.

### **/k admin camp create|destroy (player)**
Create a new Barbarian Camp for the given player at your location, or destroy the current camp of the given player.

### **/k admin capture (town) (kingdom)**
Force the given town to be captured by the given kingdom, just like if a player destroyed the monument critical blocks.

### **/k admin claim [radius|auto|undo] [(value)]**
Claim a chunk for the adjacent Town or Capital. Ignores Favor checks. Use no arguments to claim only the chunk in which the player’s standing. Use "/k admin claim radius (value)" to claim a region of chunks centered around the player. Use "/k admin claim auto" to claim chunks as you move through the wild. Use "/k admin claim undo" to remove the claimed land for the previous claim command, up to 10 times.

### **/k admin flag kingdom|capital|town|sanctuary|ruin (name)|all [(flag)|reset] [(value)]**
Sets the given property flag to the specified value. See the [property flags page](https://github.com/Rumsfield/konquest/wiki/Properties) for details.
* **/k admin flag kingdom|capital|town|sanctuary|ruin (name)|all**: Lists all property flags for the given territory/kingdom, or gives a summary of all territories.
* **/k admin flag kingdom|capital|town|sanctuary|ruin (name) (flag)|reset**: Returns the current value of the given flag for the given territory/kingdom, or resets all flags to values from the current properties.yml file.
* **/k admin flag kingdom|capital|town|sanctuary|ruin (name) (flag) (value)**: Sets a new value for the given flag for the given territory/kingdom.

### **/k admin help [(page)]**
Displays a list of all admin commands with descriptions in the chat box.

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

### **/k admin list [kingdom|town|camp|ruin|sanctuary] [(page)]**
List all territories of the given type.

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
