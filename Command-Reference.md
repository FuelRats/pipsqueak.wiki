
MechaSqueak is a IRC chat bot for the FuelRats IRC server. It's major function is to provide integration between the IRC server and the FuelRats Rescue log system. It also assists in reciting information by way of [Facts](), and also has a few extra useful functions like starsystem search.

Commands are written in standard `!Command <Required Parameter> [Optional parameter]` format. Each command detail section contains: the command's syntax (or usage), a description (along with any additional usage notes), aliases, permission required (on the FuelRats IRC server), and links to any directly related commands.

#Command List
_Click on commands for more details._

Command | Description
--------|------------
[`!active <Client Name|Board Index>`](#active) | Toggles the active status of a case.
[`!assign <Client Name|Board Index> <Rat1> [Rat2] [Rat3]...`](#assign) | Assigns rats to a client's case.
[`!clear <Client Name|Board Index> [First Limpet Sender]`](#clear) | Marks a case as closed, and adds the first limpet sender to the case if specified.
[`!closed`](#closed) | Lists the last 5 closed rescues, and their corresponding database IDs.
[`!cmdr <Client Name|Board Index> <CMDR name>`](#cmdr) | Sets a client's in-game CMDR name.
[`!codered <Client Name|Board Index>`](#codered) | Toggles the code red status of a case.
[`!delete <Database ID|List>`](#delete) | Deletes a rescue, or lists rescues up for deletion.
[`!epic <Client Name|Board Index>`](#epic) | Toggles the Epic status of a case.
[`!flush`](#flush) | Resets cached RatNames. Helps with bugged rag names on !assign.
[`!grab <Client Name>`](#grab) | Grabs the last message the client sent, and adds it to their case.
[`!host`](#host) | Shows you your current host to verify priviliges.
[`!inject <Client Name|Board Index> <Text to Add>`](#inject) | Injects a custom line of text into the client's case. If no case is found, a new case is opened.
[`!ircnick <Client Name|Board Index> <New Client Name>`](#ircnick) | Sets a new client name for the case.
[`!list [-iru@]`](#list) | List the currently active, open cases.<br>Parameters:<br>`i`: lists inactive cases.<br>`r`: Show assigned rats.<br>`u`: Show only cases with no assigned rats.<br>`@`: show case ids.
[`!md <Client Name|Board Index> <Reason for Deletion>`](#md) | Marks a case as closed, and adds it to the Marked for Deletion List™.
[`!mdlist`](#mdlist) | Shows the Marked for Deletion List™.
[`!mdremove <Database ID>`](#mdremove) | Removes a case from the Marked for Deletion List™.<br>Does NOT reopen the case!
[`!pc <Client Name|Board Index>`](#pc) | Sets a case's platform to PC.
[`!pwl <Client Name|Board Index>`](#pwl) | Creates and shortens the link for the paperwork of a case.
[`!quote <Client Name|Board Index>`](#quote) | Recites all known information for the specified open case.
[`!quoteid <Database ID>`](#quoteid) | Recites all known information for the specified Database ID.
[`!ratid <Rat Name>`](#ratid) | Gets a rats' ID from the API.
[`!refreshboard`](#refreshboard) | Forcefully resets the board, and grabs fresh information from the API.<br>WARNING: Use with care, usage resets board numbers.
[`!reopen <Database ID>`](#reopen) | Reopens a case.
[`!scan <query>`](#scan) | Used for system name detection testing.
[`!search <Search query>`](#search) | Searches for and sugguests possible system names which match the given search query.
[`!short <URL> [desired keyword]`](#short) | shortens a url.<br>If a keyword is specified, it will be used if it's not used already.
[`!sub <Client Name|Board Index> <Line Number> [Replacement Text]`](#sub) | Substitute or delete an existing line of text to the client's case.<br>DOES NOT perform autocorrection/autodetection!
[`!sys <Client Name|Board Index> <System Name>`](#sys) | Sets a case's system.
[`!sysrefresh [-f]`](#sysrefresh) | Refreshes the starsystem database. Reports the last refresh time otherwise.<br>Parameters:<br>`f`: Forces the refresh even if data is stale.
[`!sysstats`](#sysstats) | Provides statistics of the system search database.
[`!title <Client Name|Board Index> <Title to set>`](#title) | Sets the Operation title of a rescue.
[`!unassign <Client Name|Board Index> <Rat1> [rat2] [rat3]`](#unassign) | Removes rats from a client's case.
[`!version`](#version) | Shows the bot's current version and uptime.
[`!xb <Client Name|Board Index>`](#xb) | Sets a case's platform to Xbox.

# Case Management

##!active
>**Usage:** `!active <Client Name|Board Index>`
>
>_Toggles the active status of a case._
>
>**Aliases:** `!activate`, `!inactive`, `!deactivate`  
>**Permission:** Rat


##!assign
>**Usage:** `!assign <Client Name|Board Index> <Rat1> [Rat2] [Rat3]...`
>
>_Assigns rats to a client's case._
>
>**Aliases:** `!add`, `!go`  
>**Permission:** Rat  
>**Related:** [`!unassign`](#unassign)


##!clear
>**Usage:** `!clear <Client Name|Board Index> [First Limpet Sender]`
>
>_Marks a case as closed, and adds the first limpet sender to the case if specified.<br><br>Notes:<br>Setting the first limpet sender only works if the rat is properly registered with the API.<br>Dispatchers are encouraged to always specify the first limpet when able._
>
>**Aliases:** `!close`  
>**Permission:** Rat  
>**Related:** [`!reopen`](#reopen)


##!cmdr
>**Usage:** `!cmdr <Client Name|Board Index> <CMDR name>`
>
>_Sets a client's in-game CMDR name._
>
>**Aliases:** `!commander`  
>**Permission:** Rat


##!codered
>**Usage:** `!codered <Client Name|Board Index>`
>
>_Toggles the code red status of a case._
>
>**Aliases:** `!casered`, `!cr`  
>**Permission:** Rat


##!delete
>**Usage:** `!delete <Database ID|List>`
>
>_Deletes a rescue, or lists rescues up for deletion._
>
>**Permission:** Overseer  
>**Related:** [`!md`](#md), [`!mdlist`](#mdlist), [`!mdremove`](#mdremove)


##!epic
>**Usage:** `!epic <Client Name|Board Index>`
>
>_Toggles the Epic status of a case._
>
>**Permission:** Rat


##!grab
>**Usage:** `!grab <Client Name>`
>
>_Grabs the last message the client sent, and adds it to their case._
>
>**Permission:** Rat  
>**Related:** [`!inject`](#inject), [`!sub`](#sub)


##!inject
>**Usage:** `!inject <Client Name|Board Index> <Text to Add>`
>
>_Injects a custom line of text into the client's case. If no case is found, a new case is opened._
>
>**Permission:** Rat  
>**Related:** [`!grab`](#grab), [`!sub`](#sub)

##!ircnick
>**Usage:** `!ircnick <Client Name|Board Index> <New Client Name>`
>
>_Sets a new client name for the case.<br><br>WARNING:<br> Changing the client name will change the name associated with the case. If the new name does not exactly match the client's IRC nick, certain functions might break!_
>
>**Aliases:** `!nick`, `!nickname`  
>**Permission:** Rat

##!pc
>**Usage:** `!pc <Client Name|Board Index>`
>
>_Sets a case's platform to PC._
>
>**Permission:** Rat  
>**Related:** [`!xb`](#xb)


##!pwl
>**Usage:** `!pwl <Client Name|Board Index>`
>
>_Creates and shortens the link for the paperwork of a case.<br><br>Notes:<br>!clear performs the same operation while closing a case._
>
>**Aliases:** `!pwlink`, `!paperwork`, `!paperworklink`  
>**Permission:** Rat


##!quote
>**Usage:** `!quote <Client Name|Board Index>`
>
>_Recites all known information for the specified open case._
>
>**Permission:** Rat  
>**Related:** [`!list`](#list), [`!quoteid`](#quoteid)


##!quoteid
>**Usage:** `!quoteid <Database ID>`
>
>_Recites all known information for the specified Database ID._
>
>**Permission:** Overseer  
>**Related:** [`!list`](#list), [`!quote`](#quote)


##!reopen
>**Usage:** `!reopen <Database ID>`
>
>_Reopens a case._
>
>**Permission:** Overseer  
>**Related:** [`!clear`](#clear)


##!sub
>**Usage:** `!sub <Client Name|Board Index> <Line Number> [Replacement Text]`
>
>_Substitute or delete an existing line of text to the client's case.<br>(DOES NOT perform autocorrection/autodetection!)_
>
>**Permission:** Rat  
>**Related:** [`!grab`](#grab), [`!inject`](#inject)


##!sys
>**Usage:** `!sys <Client Name|Board Index> <System Name>`
>
>_Sets a case's system._
>
>**Aliases:** `!system`, `!loc`, `!location`  
>**Permission:** Rat


##!title
>**Usage:** `!title <Client Name|Board Index> <Title to set>`
>
>_Sets the Operation title of a rescue._
>
>**Permission:** Rat


##!unassign
>**Usage:** `!unassign <Client Name|Board Index> <Rat1> [rat2] [rat3]`
>
>_Removes rats from a client's case._
>
>**Aliases:** `!deassign`, `!rm`, `!remove`, `!standdown`  
>**Permission:** Rat  
>**Related:** [`!assign`](#assign)


##!xb
>**Usage:** `!xb <Client Name|Board Index>`
>
>_Sets a case's platform to Xbox._
>
>**Aliases:** `(don't worry about it)`  
>**Permission:** Rat  
>**Related:** [`!pc`](#pc)

# Board Management

##!closed
>**Usage:** `!closed`
>
>_Lists the last 5 closed rescues, and their corresponding database IDs._
>
>**Aliases:** `!recent`  
>**Permission:** Rat


##!list
>**Usage:** `!list [-iru@]`
>
>_List the currently active, open cases.<br><br>Parameters:<br>`i`: lists inactive cases.<br>`r`: Show assigned rats.<br>`u`: Show only cases with no assigned rats.<br>`@`: show case ids._
>
>**Permission:** Rat  
>**Related:** [`!quote`](#quote), [`!quoteid`](#quoteid), [`!refreshboard`](#refreshboard)


##!refreshboard
>**Usage:** `!refreshboard`
>
>_Forcefully resets the board, and grabs fresh information from the API.<br>WARNING: Use with care, usage resets board numbers.<br>(kinda went overBOARD with those aliases. hah. puns.)_
>
>**Aliases:** `!resetboard`, `!forceresetboard`, `!forcerefreshboard`, `!frb`, `!fbr`, `!boardrefresh`  
>**Permission:** Overseer  
>**Related:** [`!list`](#list)


#Marked for Deletion List™

##!md
>**Usage:** `!md <Client Name|Board Index> <Reason for Deletion>`
>
>_Marks a case as closed, and adds it to the Marked for Deletion List™. (Don't use this without a reason!)_
>
>**Aliases:** `!mdadd`  
>**Permission:** Rat  
>**Related:** [`!delete`](#delete), [`!mdlist`](#mdlist), [`!mdremove`](#mdremove)


##!mdlist
>**Usage:** `!mdlist`
>
>_Shows the Marked for Deletion List™. (For cool people only)_
>
>**Permission:** Overseer  
>**Related:** [`!delete`](#delete), [`!md`](#md), [`!mdremove`](#mdremove)


##!mdremove
>**Usage:** `!mdremove <Database ID>`
>
>_Removes a case from the Marked for Deletion List™. (Does NOT reopen the case!)_
>
>**Aliases:** `!mdremove`, `!mdr`, `!mdd`, `!mddeny`  
>**Permission:** Overseer  
>**Related:** [`!delete`](#delete), [`!md`](#md), [`!mdlist`](#mdlist)


#System Search 

##!search
>**Usage:** `!search <Search query>`
>
>_Searches for and sugguests possible system names which match the given search query._
> 
>**Permission:** None  
>**Related:** [`!sysstats`](#sysstats), [`!sysrefresh`](#sysrefresh)


##!sysstats
>**Usage:** `!sysstats`
>
>_Provides statistics of the system search database._
>
>**Permission:** None  
>**Related:** [`!search`](#search), [`!sysrefresh`](#sysrefresh)


##!sysrefresh
>**Usage:** `!sysrefresh [-f]`
>
>_Refreshes the starsystem database. Reports the last refresh time otherwise.<br><br>Parameters:<br>`f`: Forces the refresh even if data is stale._
>
>**Permission:** Overseer (halfop|op)  
>**Related:** [`!search`](#search), [`!sysstats`](#sysstats)


#Shortener

##!short
>**Usage:** `!short <URL> [desired keyword]`
>
>_shortens a url.<br>If a keyword is specified, it will be used if it's not used already._
>
>**Aliases:** `!shortener`, `!shorten`  
>**Permission:** Rat  


#Debug/Utility

##!flush
>**Usage:** `!flush`
>
>_Resets cached RatNames. Helps with bugged rag names on !assign._
>
>**Aliases:** `!resetnames`, `!rn`, `!flushnames`, `!fn`  
>**Permission:** Rat


##!host
>**Usage:** `!host`
>
>_Shows you your current host to verify priviliges._
>
>**Permission:** None


##!ratid
>**Usage:** `!ratid <Rat Name>`
>
>_Gets a rats' ID from the API._
>
>**Aliases:** `!id`  
>**Permission:** Rat


##!scan
>**Usage:** `!scan <query>`
>
>_Used for system name detection testing._
>
>**Permission:** Rat  


##!version
>**Usage:** `!version`
>
>_Shows the bot's current version and uptime._
>
>**Aliases:** `!uptime`  
>**Permission:** None



#####_Template_

##!
>**Usage:** `!`
>
>__
>
>**Aliases:** `!`, `!`  
>**Permission:** Rat  
>**Related:** [`!`](#), [`!`](#)