*Disclaimer: This page is a work in progress, and will be fully filled out within the next few days.*

## Rat Board
|Command                                              |Aliases                                 |Permission|Description                                                                                                                                                                           |
|-----------------------------------------------------|----------------------------------------|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|`!active <Client Name|Case #>`                       |`!activate` `!inactive` `!deactivate`   |Rat       |Toggles the active status of a case.                                                                                                                                                  |
|`!assign <Client Name|Case #> <Rat1> [rat2] [rat3] ` |`!add` `!go`                            |Rat       |Assigns rat(s) to a case.                                                                                                                                                             |
|`!clear <Client Name|Case #> [First Limpet Sender]`  |`!close`                                |Rat       |Marks a case as closed, and adds the first limpet sender to the case if specified.                                                                                                    |
|`!closed`                                            |`!recent`                               |Rat       |Lists the last 5 closed rescues, and their corresponding database IDs.                                                                                                                |
|`!cmdr <Client Name|Case #> <CMDR name>`             |`!commander`                            |Rat       |Sets a client's in-game CMDR name.                                                                                                                                                    |
|`!codered <Client Name|Case #>`                      |`!casered` `!cr`                        |Rat       |Toggles the code red status of a case.                                                                                                                                                |
|`!delete <Rescue ID|List>`                           |`N/A`                                   |Overseer  |Deletes a rescue, or lists rescues up for deletion.                                                                                                                                   |
|`!epic <Client Name|Case #>`                         |`N/A`                                   |Rat       |Toggles the Epic status of a case.                                                                                                                                                    |
|`!flush`                                             |`!resetnames` `!rn` `!flushnames` `!fn` |Rat       |Resets cached RatNames. Helps with bugged rag names on !assign                                                                                                                        |
|`!grab <Client Name>`                                |`N/A`                                   |Rat       |Grabs the last message the client sent, and adds it to their case.                                                                                                                    |
|`!host`                                              |`N/A`                                   |None      |Shows you your current host to verify priviliges.                                                                                                                                     |
|`!inject <Client Name|Case #> <Text to Add>`         |`N/A`                                   |Rat       |Injects a custom line of text into the client's case. If no case is found, a new case is opened.                                                                                      |
|`!list [-iru@]`                                      |`N/A`                                   |Rat       |List the currently active, open cases.<br>Parameters:<br>`i`: lists inactive cases.<br>`r`: Show assigned rats.<br>`u`: Show only cases with no assigned rats.<br>`@`: show case ids. |
|`!md <Client Name|Case #> <Reason for Deletion>`     |`!mdadd`                                |Rat       |Marks a case as closed, and adds it to the Marked for Deletion List™.                                                                                                                 |
|`!mdlist`                                            |`N/A`                                   |Overseer  |Shows the Marked for Deletion List™. (For cool people only)                                                                                                                           |
|`!mdremove <Rescue ID>`                              |`mdremove` `mdr` `mdd` `mddeny`         |Overseer  |Removes a case from the Marked for Deletion List™ (Does NOT reopen the case!)                                                                                                         |
|`!pc <Client Name|Case #>`                           |`N/A`                                   |Rat       |Sets a case's platform to PC                                                                                                                                                          |
|`!pwl <Client Name|Case #>`                          |`!pwlink` `!paperwork` `!paperworklink` |Rat       |Creates and shortens the link for the paperwork of a case.                                                                                                                            |
|`!quote`        | | | |
|`!quoteid`      | | | |
|`!ratid`        | | | |
|`!refreshboard` | | | |
|`!reopen`       | | | |
|`!sub`          | | | |
|`!sys`          | | | |
|`!title`        | | | |
|`!unassign`     | | | |
|`!version`      | | | |
|`!xb`           | | | | 

### CmdSectionTemplate
    Usage: !cmd <param> [oparam]
    Description: DESCRIPTION
    Permission: PERMISSION
    Aliases: !alias
             !alias2
    

clapton notes 

    finish ratboard (obviously)
    Simplify table, Expand into command sections below.
    Sort by function (board, case/rescue, mdl, debug/utility, etc????)
    add facts, search, and shortener modules.