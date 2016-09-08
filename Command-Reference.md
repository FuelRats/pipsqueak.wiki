_Disclaimer: This page is a work in progress, and will be fully filled out within the next few days._

# Rat Board
|Command                                                      |Description                                                                                                                                                                           |
|-------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|`!active <Client Name|Case #>`                               |Toggles the active status of a case.                                                                                                                                                  |
|`!assign <Client Name|Case #> <Rat1> [rat2] [rat3]`          |Assigns rats to a client's case.                                                                                                                                                      |
|`!clear <Client Name|Case #> [First Limpet Sender]`          |Marks a case as closed, and adds the first limpet sender to the case if specified.                                                                                                    |
|`!closed`                                                    |Lists the last 5 closed rescues, and their corresponding database IDs.                                                                                                                |
|`!cmdr <Client Name|Case #> <CMDR name>`                     |Sets a client's in-game CMDR name.                                                                                                                                                    |
|`!codered <Client Name|Case #>`                              |Toggles the code red status of a case.                                                                                                                                                |
|`!delete <Rescue ID|List>`                                   |Deletes a rescue, or lists rescues up for deletion.                                                                                                                                   |
|`!epic <Client Name|Case #>`                                 |Toggles the Epic status of a case.                                                                                                                                                    |
|`!flush`                                                     |Resets cached RatNames. Helps with bugged rag names on !assign                                                                                                                        |
|`!grab <Client Name>`                                        |Grabs the last message the client sent, and adds it to their case.                                                                                                                    |
|`!host`                                                      |Shows you your current host to verify priviliges.                                                                                                                                     |
|`!inject <Client Name|Case #> <Text to Add>`                 |Injects a custom line of text into the client's case. If no case is found, a new case is opened.                                                                                      |
|`!list [-iru@]`                                              |List the currently active, open cases.<br>Parameters:<br>`i`: lists inactive cases.<br>`r`: Show assigned rats.<br>`u`: Show only cases with no assigned rats.<br>`@`: show case ids. |
|`!md <Client Name|Case #> <Reason for Deletion>`             |Marks a case as closed, and adds it to the Marked for Deletion List™.                                                                                                                 |
|`!mdlist`                                                    |Shows the Marked for Deletion List™. (For cool people only)                                                                                                                           |
|`!mdremove <Rescue ID>`                                      |Removes a case from the Marked for Deletion List™ (Does NOT reopen the case!)                                                                                                         |
|`!pc <Client Name|Case #>`                                   |Sets a case's platform to PC.                                                                                                                                                         |
|`!pwl <Client Name|Case #>`                                  |Creates and shortens the link for the paperwork of a case.                                                                                                                            |
|`!quote <Client Name|Case #>`                                |Recites all known information for the specified open case.                                                                                                                            |
|`!quoteid <Rescue ID>`                                       |Recites all known information for the specified rescue ID.                                                                                                                            |
|`!ratid <ratname>`                                           |Gets a rats' ID from the API.                                                                                                                                                         |
|`!refreshboard`                                              |Forcefully resets the board, and grabs fresh information from the API.<br>WARNING: Use with care, usage resets board numbers.                                                         |
|`!reopen <Rescue ID>`                                        |Reopens a case.                                                                                                                                                                       |
|`!sub <Client Name|Case #> <Line Number> [Replacement Text]` |Substitute or delete an existing line of text to the client's case.<br> DOES NOT perform autocorrection/autodetection                                                                 |
|`!sys <Client Name|Case #> <System Name>`                    |Sets a case's system.                                                                                                                                                                 |
|`!title <Client Name|Case #> <Title to set>`                 |Sets the Operation title of a rescue.                                                                                                                                                 |
|`!unassign <Client Name|Case #> <Rat1> [rat2] [rat3]`        |Removes rats from a client's case.                                                                                                                                                    |
|`!version`                                                   |Shows the bot's current version and uptime.                                                                                                                                           |
|`!xb <Client Name|Case #>`                                   |Sets a case's platform to Xbox.                                                                                                                                                       |


##`!active`
>Toggles the active status of a case.
>  
>**Usage:** `!active <Client Name|Case #>`  
>**Permission:** `Rat`  
>**Aliases:** `!activate` `!inactive` `!deactivate`  
>**Example:** `!active 2` `!active AClient`  


##`!assign`
>Assigns rats to a client's case.
>  
>**Usage:** `!assign <Client Name|Case #> <Rat1> [rat2] [rat3]`  
>**Permission:** `Rat`  
>**Aliases:** `!add` `!go`  
>**Example:**  


##`!clear`
>Marks a case as closed, and adds the first limpet sender to the case if specified.
>  
>**Usage:** `!clear <Client Name|Case #> [First Limpet Sender]`  
>**Permission:** `Rat`  
>**Aliases:** `!close`  
>**Example:**  


##`!closed`
>Lists the last 5 closed rescues, and their corresponding database IDs.
>  
>**Usage:** `!closed`  
>**Permission:** `Rat`  
>**Aliases:** `!recent`  
>**Example:**  


##`!cmdr`
>Sets a client's in-game CMDR name.
>  
>**Usage:** `!cmdr <Client Name|Case #> <CMDR name>`  
>**Permission:** `Rat`  
>**Aliases:** `!commander`  
>**Example:**  


##`!codered`
>Toggles the code red status of a case.
>  
>**Usage:** `!codered <Client Name|Case #>`  
>**Permission:** `Rat`  
>**Aliases:** `!casered` `!cr`  
>**Example:**  


##`!delete`
>Deletes a rescue, or lists rescues up for deletion.
>  
>**Usage:** `!delete <Rescue ID|List>`  
>**Permission:** `Overseer`  
>**Aliases:**  
>**Example:**  


##`!epic`
>Toggles the Epic status of a case.
>  
>**Usage:** `!epic <Client Name|Case #>`  
>**Permission:** `Rat`  
>**Aliases:**  
>**Example:**  


##`!flush`
>Resets cached RatNames. Helps with bugged rag names on !assign
>  
>**Usage:** `!flush`  
>**Permission:** `Rat`  
>**Aliases:** `!resetnames` `!rn` `!flushnames` `!fn`  
>**Example:**  


##`!grab`
>Grabs the last message the client sent, and adds it to their case.
>  
>**Usage:** `!grab <Client Name>`  
>**Permission:** `Rat`  
>**Aliases:**  
>**Example:**  


##`!host`
>Shows you your current host to verify priviliges.
>  
>**Usage:** `!host`  
>**Permission:** `None`  
>**Aliases:**  
>**Example:**  


##`!inject`
>Injects a custom line of text into the client's case. If no case is found, a new case is opened.
>  
>**Usage:** `!inject <Client Name|Case #> <Text to Add>`  
>**Permission:** `Rat`  
>**Aliases:**  
>**Example:**  


##`!list`
>List the currently active, open cases.<br>Parameters:<br>`i`: lists inactive cases.<br>`r`: Show assigned rats.<br>`u`: Show only cases with no assigned rats.<br>`@`: show case ids.
>  
>**Usage:** `!list [-iru@]`  
>**Permission:** `Rat`  
>**Aliases:**  
>**Example:**  


##`!md`
>Marks a case as closed, and adds it to the Marked for Deletion List™.
>  
>**Usage:** `!md <Client Name|Case #> <Reason for Deletion>`  
>**Permission:** `Rat`  
>**Aliases:** `!mdadd`  
>**Example:**  


##`!mdlist`
>Shows the Marked for Deletion List™. (For cool people only)
>  
>**Usage:** `!mdlist`  
>**Permission:** `Overseer`  
>**Aliases:**  
>**Example:**  


##`!mdremove`
>Removes a case from the Marked for Deletion List™ (Does NOT reopen the case!)
>  
>**Usage:** `!mdremove <Rescue ID>`  
>**Permission:** `Overseer`  
>**Aliases:** `!mdremove` `!mdr` `!mdd` `!mddeny`  
>**Example:**  


##`!pc`
>Sets a case's platform to PC.
>  
>**Usage:** `!pc <Client Name|Case #>`  
>**Permission:** `Rat`  
>**Aliases:**  
>**Example:**  


##`!pwl`
>Creates and shortens the link for the paperwork of a case.
>  
>**Usage:** `!pwl <Client Name|Case #>`  
>**Permission:** `Rat`  
>**Aliases:** `!pwlink` `!paperwork` `!paperworklink`  
>**Example:**  


##`!quote`
>Recites all known information for the specified open case.
>  
>**Usage:** `!quote <Client Name|Case #>`  
>**Permission:** `Rat`  
>**Aliases:**  
>**Example:**  


##`!quoteid`
>Recites all known information for the specified rescue ID.
>  
>**Usage:** `!quoteid <Rescue ID>`  
>**Permission:** `Rat`  
>**Aliases:**  
>**Example:**  


##`!ratid`
>Gets a rats' ID from the API.
>  
>**Usage:** `!ratid <ratname>`  
>**Permission:** `Rat`  
>**Aliases:** `!id`  
>**Example:**  


##`!refreshboard`
>Forcefully resets the board, and grabs fresh information from the API.<br>WARNING: Use with care, usage resets board numbers.
>  
>**Usage:** `!refreshboard`  
>**Permission:** `Overseer`  
>**Aliases:** `!resetboard` `!forceresetboard` `!forcerefreshboard` `!frb` `!fbr` `!boardrefresh`  
>**Example:**  


##`!reopen`
>Reopens a case.
>  
>**Usage:** `!reopen <Rescue ID>`  
>**Permission:** `Overseer`  
>**Aliases:**  
>**Example:**  


##`!sub`
>Substitute or delete an existing line of text to the client's case.<br> DOES NOT perform autocorrection/autodetection
>  
>**Usage:** `!sub <Client Name|Case #> <Line Number> [Replacement Text]`  
>**Permission:** `Rat`  
>**Aliases:**  
>**Example:**  


##`!sys`
>Sets a case's system.
>  
>**Usage:** `!sys <Client Name|Case #> <System Name>`  
>**Permission:** `Rat`  
>**Aliases:** `!system` `!loc` `!location`  
>**Example:**  


##`!title`
>Sets the Operation title of a rescue.
>  
>**Usage:** `!title <Client Name|Case #> <Title to set>`  
>**Permission:** `Rat`  
>**Aliases:**  
>**Example:**  


##`!unassign`
>Removes rats from a client's case.
>  
>**Usage:** `!unassign <Client Name|Case #> <Rat1> [rat2] [rat3]`  
>**Permission:** `Rat`  
>**Aliases:** `!deassign` `!rm` `!remove` `!standdown`  
>**Example:**  


##`!version`
>Shows the bot's current version and uptime.
>  
>**Usage:** `!version`  
>**Permission:** `None`  
>**Aliases:** `!uptime`  
>**Example:**  


##`!xb`
>Sets a case's platform to Xbox.
>  
>**Usage:** `!xb <Client Name|Case #>`  
>**Permission:** `Rat`  
>**Aliases:** `(don't worry about it)`  
>**Example:**  


*for reference*
##`!CmdSectionTemplate`
>DESCRIPTION
>  
>**Usage:** `!CmdSectionTemplate <param> [oparam]`  
>**Permission**: `PERMISSION`  
>**Aliases**: `!alias` `!alias2`  
>**Example**:  `!cmdsectiontemplate exampleParam exampleOptionalParam`  