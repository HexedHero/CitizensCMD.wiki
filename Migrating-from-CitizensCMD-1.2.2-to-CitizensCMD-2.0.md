# **CitizensCMD 2.0**

A lot of things changed from the previous version to this one.  
It was a **complete rewrite** of the plugin, so quite a few things changed.  

# **1 - CitizensCMD folder**

When starting the server with the new version you'll notice that 2 folders will be made.  
**data** - _Contains the saves and the cooldowns._  
**lang** - _Contains the messages for specific languages._

Do not delete the old **Saves.yml** - _yet_.

# **2 - Saves.yml**

The new saves.yml uses a different format to storing the data.  
Since it was confusing and buggy before, I decided to change to a better version.  
Don't worry, your data wont be lost.

The new format looks like this:
```YML
npc-data: // indentifier
  npc-1: // npc id
    cooldown: 0 // the cooldown to use the npc; default value can be changed in the config.yml
    right-click-commands: // list with right click commands
      - '[essentials.heal] heal' // the permission node is now inside the '[]' and the command is after
    left-click-commands: [] // list with left click commands; yes, left clicking is now supported
    price: 0 // the price, new feature gives the ability to charge for clicks; default value is 0
```

# **3 - Converting old to the new saves.yml**

I created the website [**CitizensCMD Converter**](https://mattmoreira.me/citizenscmd/converter) to allow you to not lose your data nor have to set it all up again.
So head over to the [**converter**](https://mattmoreira.me/citizenscmd/converter).

![](https://i.imgur.com/Ah5jabm.png)

* Click on **choose a file..** and select your old **Saves.yml**, remember the old one has a capital _**S**_.
* Click **convert**.  
  _If everything was done correctly it should look something like this:_
  ![](https://i.imgur.com/a6s7sSY.png)
* Now click on **Click to copy**! _If it doesn't copy everything automatically just select everything and copy it._  
  ![](https://i.imgur.com/FTqF4jI.png)

# **4 - Lastly**
Now that you have the converted version copied, just go do _plugins/CitizensCMD/data_ and open the file **saves.yml** and paste everything in there. Now start the server or if the server is already on just do _/npcmd reload_.  
If everything was done right everything should be there and ready to use!  
_You can now delete the old Saves.yml, Messages.yml and Cooldowns.yml._ _(NOT the ones on the data folder)_

# Known problems
Due to some limitations there is some commands that may not be copied. If your command contain any { or } it has a chance of not being copied.  
The cooldowns file will be lost, the old one will not work on the new one, so please note which NPCs have one time clicks (_-1_) and re add it yourself on the cooldowns.yml then reload the plugin.  
If you encounter any issue please open an [issue](https://github.com/ipsk/CitizensCMD/issues) here and let me know!







