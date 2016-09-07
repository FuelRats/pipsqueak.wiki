*Disclaimer: This page is a work in progress, and will be fully filled out within the next few days.*

## Rat Board
|Command         |Aliases                                 |Permission|Description                                                                                                                                                                           |Usage                                                |
|----------------|----------------------------------------|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------|
|`!active`       |`!activate` `!inactive` `!deactivate`   |Rat       |Toggles the active status of a case.                                                                                                                                                  |`!active <Client Name|Case #>`                       |
|`!assign`       |`!add` `!go`                            |Rat       |Assigns rat(s) to a case.                                                                                                                                                             |`!assign <Client Name|Case #> <Rat1> [rat2] [rat3] ` |
|`!clear`        |`!close`                                |Rat       |Marks a case as closed, and adds the first limpet sender to the case if specified.                                                                                                    |`!clear <Client Name|Case #> [First Limpet Sender]`  |
|`!closed`       |`!recent`                               |Rat       |Lists the last 5 closed rescues, and their corresponding database IDs.                                                                                                                |`!closed`                                            |
|`!cmdr`         |`!commander`                            |Rat       |Sets a client's in-game CMDR name.                                                                                                                                                    |`!cmdr <Client Name|Case #> <CMDR name>`             |
|`!codered`      |`!casered` `!cr`                        |Rat       |Toggles the code red status of a case.                                                                                                                                                |`!codered <Client Name|Case #>`                      |
|`!delete`       |`N/A`                                   |Overseer  |Deletes a rescue, or lists rescues up for deletion.                                                                                                                                   |`!delete <Rescue ID|List>`                           |
|`!epic`         |`N/A`                                   |Rat       |Toggles the Epic status of a case.                                                                                                                                                    |`!epic <Client Name|Case #>`                         |
|`!flush`        |`!resetnames` `!rn` `!flushnames` `!fn` |Rat       |Resets cached RatNames. Helps with bugged rag names on !assign                                                                                                                        |`!flush`                                             |
|`!grab`         |`N/A`                                   |Rat       |Grabs the last message the client sent, and adds it to their case.                                                                                                                    |`!grab <Client Name>`                                |
|`!host`         |`N/A`                                   |None      |Shows you your current host to verify priviliges.                                                                                                                                     |`!host`                                              |
|`!inject`       |`N/A`                                   |Rat       |Injects a custom line of text into the client's case. If no case is found, a new case is opened.                                                                                      |`!inject <Client Name|Case #> <Text to Add>`         |
|`!list`         |`N/A`                                   |Rat       |List the currently active, open cases.<br>Parameters:<br>`i`: lists inactive cases.<br>`r`: Show assigned rats.<br>`u`: Show only cases with no assigned rats.<br>`@`: show case ids. |`!list [-iru@]`                                      |
|`!md`           |`!mdadd`                                |Rat       |Marks a case as closed, and adds it to the Marked for Deletion List™.                                                                                                                 |`!md <Client Name|Case #> <Reason for Deletion>`     |
|`!mdlist`       |`N/A`                                   |Overseer  |Shows the Marked for Deletion List™. (For cool people only)                                                                                                                           |`!mdlist`                                            |
|`!mdremove`     |`mdremove` `mdr` `mdd` `mddeny`         |Overseer  |Removes a case from the Marked for Deletion List™ (Does NOT reopen the case!)                                                                                                         |`!mdremove <Rescue ID>`                              |
|`!pc`           |`N/A`                                   |Rat       |Sets a case's platform to PC                                                                                                                                                          |`!pc <Client Name|Case #>`                           |
|`!pwl`          |`!pwlink` `!paperwork` `!paperworklink` |Rat       |Creates and shortens the link for the paperwork of a case.                                                                                                                            |`!pwl <Client Name|Case #>`                          |
|`!quote`        | | | |`!quote`        |
|`!quoteid`      | | | |`!quoteid`      |
|`!ratid`        | | | |`!ratid`        |
|`!refreshboard` | | | |`!refreshboard` |
|`!reopen`       | | | |`!reopen`       |
|`!sub`          | | | |`!sub`          |
|`!sys`          | | | |`!sys`          |
|`!title`        | | | |`!title`        |
|`!unassign`     | | | |`!unassign`     |
|`!version`      | | | |`!version`      |
|`!xb`           | | | |`!xb`           | 



clapton notes:  
finish ratboard (obviously)
Simplify table, Expand into command sections below.
Sort by function (board, case/rescue, mdl, debug/utility, etc????)  
add facts, search, and shortener modules.