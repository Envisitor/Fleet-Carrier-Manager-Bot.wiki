# Welcome to the Fleet-Carrier-Manager-Bot wiki!

## Introduction
The bot is used to keep track of the status of the flying commanders.
The bot creates roles, which the server members can assign to themselves by command.
If an overview (number of role members, list of role members, etc.) is retrieved, only the freely available information is retrieved from the server.
No data is stored.

## Commands
The bot accepts the following commands:

* `!!setup`: The server-owner can use this command to setup the necessary roles.
* `!!participate` / `!!part`: This command gives the sending user the `Participant`- and `Follow`-role. Last one should be changed if necessary.
* `!!docked`: This command gives the sending user the `Docked`-role and removes other status-roles.
* `!!undocked`: This command gives the sending user the `Undocked`-role and removes other status-roles.
* `!!follow`: This command gives the sending user the `Follow`-role and removes other status-roles.
* `!!list`: Without any further arguments this command returns a list of all roles created by the bot and the amount of members which have these roles.
If you add the name of a role created by the bot the command returns a list of members who have the given role.

You find further information regarding the commands and roles on the related page(s) of this wiki.

