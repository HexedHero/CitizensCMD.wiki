# Commands

| Command     | Permission     | Alias | Description                   | Syntax   |
|:-----------:|:--------------:|:-----:|:-----------------------------:|:--------:|
| [/npcmd](#help)      |citizenscmd.help| help  | Displays the help.            | /npcmd   |
| [/npcmd add](#add)  |citizenscmd.add | add   | Adds a new command to the NPC.| /npcmd add <console\|none\|permission\|server> \<command\> [-l]  |
| [/npcmd cooldown](#cooldown) | citizenscmd.cooldown| cd | Sets the cooldown for the NPC.            | /npcmd cooldown <cooldown>   |
| [/npcmd price](#price)    |citizenscmd.price | p | Sets the price for the NPC.            | /npcmd price <price>   |
| [/npcmd list](#list)     |citizenscmd.list | l | Gets the list of commands.            | /npcmd list   |
| [/npcmd edit](#edit)      |citizenscmd.edit | edit | Edits a command or permission.            | /npcmd edit <cmd\|perm> <left\| right> \<id> <new cmd\|new perm>   |
| [/npcmd remove](#remove)      |citizenscmd.remove | delete, del, rem| Removes command.            | /npcmd remove <left\|right> \<id>|  
| [/npcmd reload](#reload)      |citizenscmd.reload| reload | Reloads all files.            | /npcmd reload   |

`<>` - Required, sometimes either one of the options. Example: <left\|right> either left or right should be used.  
`[]` - Optional, will work without it.

***

# Help

Use this to display ingame help. Either `/npcmd` or `/npcmd help`.  

![](https://i.imgur.com/oflsdxO.png)

# Add

This is the main command to add commands to an NPC.  
`/npcmd add <console | none | permission | server> <command> [-l]`  

| | |
|:-------:|:---------------------------------------------|
| **console**  | The command will be executed from the console |
| **none**  | No permission will be checked, it'll be just the player's basic permission |
| **permission**  | A custom permission node, for example `essentials.heal` it'll execute the command with this permission. |
| **server**  | Use this to change servers. |
| | |

`<command>` Is the command you want to execute.  
`[-l]` Is if you want that command to be a left click instead of right click.

**Examples:**  
Console:  
`/npcmd add console heal %p%` - This will be executed by the console and heal the player who clicked.  
The console will run `/heal LichtHund` where LichtHund is the player's name.  

None:  
`/npcmd add none heal` - This will be just like the player typing `/heal`, so if the player does not have the permission to heal it'll simply display the no permissions message.  

Permission:  
`/npcmd add essentials.heal heal` - This will be run by the player like `heal` but this time it'll add the permission `essentials.heal` to the player execute the command and remove the permission.

Server:  
`/npcmd add server survival` - This will send the player who clicked to the server `survival`.  

**Placeholders:**  
The two main placeholders that you can use is `%p%` or `%player%` both will be the player clicking on the NPC.  
CitizensCMD also fully supports [**PlaceholderAPI**](https://www.spigotmc.org/resources/placeholderapi.6245/)'s placeholders.

# Cooldown

This command is used to set the cooldown to the NPC, the default value can be set in the _config.yml_.  
The cooldown must be a number in seconds.

# Price

This command is used to set the price to use the NPC, the default is 0.  
When an NPC has a price it'll ask the player to confirm the click, so the player don't spend unwanted money.