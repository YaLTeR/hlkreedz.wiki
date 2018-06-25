## Client say commands
Players can use these commands by using the **say** command and prepending to the text (the text is the command name in the table below) one of the following three symbols: `/` or `.` or `!`
Commands without arguments are toggle commands; this means that saying it one time will enable a feature, and saying it again will disable the feature. All the **say** commands in this page can be used without arguments and so they will use default argument values.

|Command name  |Arguments|Description|Added by plugin|
|--------------|---------|-----------|---------------|
|`kz` \| `kzmenu` \| `menu`|        |Shows the main menu| hl_kreedz.amxx |
|`kzhelp` \| `help` \| `h`|         |Shows a MOTD window with all the commands of this page| hl_kreedz.amxx |
|`cp`          |         |Creates a checkpoint| hl_kreedz.amxx |
|`tp`          |         |Teleports to the last checkpoint| hl_kreedz.amxx |
|`unstuck`     |         |Teleports to the last checkpoint| hl_kreedz.amxx |
|`pause`       |         |Pauses the timer and freezes the player| hl_kreedz.amxx |
|`reset`       |         |Resets the timer and clears the checkpoints| hl_kreedz.amxx |
|`start`       |         |Teleports to the start button| hl_kreedz.amxx |
|`spawn` \| `respawn`|   |Teleports to the spawn point| hl_kreedz.amxx |
|`timer`       |         |Switches between different timer display modes| hl_kreedz.amxx |
|`startmsg`    |         |Switches between different timer display modes| hl_kreedz.amxx |
|`ss` \| `setstart`  |   |Sets the current position as the custom start position| hl_kreedz.amxx |
|`cs` \| `clearstart`|   |Removes the custom start position| hl_kreedz.amxx |
|`spec` \| `spectate`|   |Switches the player from/to spectator mode| hl_kreedz.amxx |
|`speclist`|   |Toggles the display of a list of spectators watching you| speclist.amxx |
|`keys` \| `showkeys`|   |Displays the pressed movement keys in the HUD| hl_kreedz.amxx |
|`invis`       |         |Makes other players invisible| hl_kreedz.amxx |
|`winvis` \| `waterinvis` \| `liquidinvis`|    |Makes most of the flowing liquids invisible| hl_kreedz.amxx |
|`dec`         |<1-6>    |Changes the number of decimals to display in times| hl_kreedz.amxx |
|`nv` \| `nightvision`|<0-2>    |Sets the nightvision mode: 0=off, 1=flashlight, 2=global| hl_kreedz.amxx |
|`slopefix`    |         |Toggles surfbug/slopebug fix. This exists 'cos the fix breaks some slopes| hl_kreedz.amxx |
|`top`         |         |Shows a menu to choose which top's records to show| hl_kreedz.amxx |
|`pure`        |<#>-<#>  |Shows the Pure records from # to #| hl_kreedz.amxx |
|`pro`         |<#>-<#>  |Shows the Pro records from # to #| hl_kreedz.amxx |
|`noob` \| `nub`|<#>-<#> |Shows the Noob records from # to #| hl_kreedz.amxx |
|`ljstats` \| `jumpstats`|      |Shows a menu to toggle displaying stats for different jump types| q_jumpstats.amxx |
|`lj` \| `lj15` \| `hj` \| `hj15`|         |Shows the 15 best Longjump/Highjump records (distance, prestrafe, sync,...)| q_jumpstats.amxx |
|`speed`       |         |Toggles the display of the horizontal speed in the center of the HUD| q_jumpstats.amxx |
|`prestrafe` \| `preshow` \| `showpre`|    |Toggles the display of prestrafe speed| q_jumpstats.amxx |
|`rtv` \| `rockthevote`| |Starts a vote for a random map| searchmaps.amxx |


The commands below are **say** commands too, but they don't need prepending a symbol to them:

|Command name  |Arguments|Description|Added by plugin|
|--------------|---------|-----------|---------------|
|`find` \| `findmaps` \| `maplist` \| `searchmaps` \| `mapsearch` |\<name\> | Shows 20 maps in the HUD containing the provided name| searchmaps.amxx |
|`listmaps`    |\<name\> <#index> |Shows paginated in the console all the maps containing the provided name starting from the entry number #index| searchmaps.amxx |
|`listmapsm`   |\<name\> <#index> |Shows in a MOTD window all the maps containing the provided name starting from the entry number #index| searchmaps.amxx |
|`listcycle`   |\<name\> <#index> |Shows paginated in the console all the maps of the mapcycle containing the provided name starting from the entry number #index| searchmaps.amxx |
|`listcyclem`  |\<name\> <#index> |Shows in a MOTD window all the maps of the mapcycle containing the provided name starting from the entry number #index| searchmaps.amxx |
|`currentmap` \| `current map` \| `thismap` \| `this map` \| `map is this`|    |Displays the current map name in chat| searchmaps.amxx |


## Server cvars
_COMING SOON!_

***

### _Open an issue regarging any suggestion, correction or clarification request for this page. Thanks!_