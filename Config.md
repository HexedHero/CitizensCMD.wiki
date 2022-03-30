# Current config.yml

```YAML
# CitizensCMD Plugin
# by Mateus Moreira @LichtHund & Maintained by HexedHero
# Wiki: https://github.com/HexedHero/CitizensCMD/wiki
# GitHub: https://github.com/HexedHero/CitizensCMD
# Spigot: https://www.spigotmc.org/resources/30224/
# 
# 
# Enables Checking for update.
check-updates: true
# 
# Available languages EN, PT, BG, RO, NO, CH
lang: EN
# 
# Toggle this on to enable using Minimessage style for message commands.
# https://docs.adventure.kyori.net/minimessage/format.html
minimessage: false
# 
# Toggle this on to enable using Minimessage style for your language files.
# https://docs.adventure.kyori.net/minimessage/format.html
minimessage-lang: false
# 
# The default npc cooldown in seconds
default-cooldown: 0
# 
# When using a NPC with price, true means that to confirm the use the player needs to seek or press shift
shift-confirm: true
# 
# Select cooldown display format, SHORT = 3m 3s | MEDIUM = 3 min 3 sec | FULL - 3 minutes 3 seconds
cooldown-time-display: MEDIUM
# 
# Disables citizens check on startup
citizens-check: true

```

`check-updates` - Can be true or false. If false it will not check for updates.  
_The high timings problem with this function from 1.2.2 has been fixed._

`lang` - Selects the language file to use. Currently supporting _English_, _Portuguese_, _Bulgarian_, _Romanian_, _Norwegian_ and _Chinese_.

`minimessage` - Switches between using Legacy or MiniMessage for message formatting.

`minimessage-lang` - Switches between using Legacy or MiniMessage for language message formatting.

`default-cooldown` - This will set the default cooldown to add to an NPC when doing the command `/npcmd add`, old commands added before you change this value will not have their cooldown changed.

`shift-confirm` - This is for the priced NPC's, if false to confirm a payment you only need to click, if true you'll need to shift click.

`cooldown-time-display` Changes how the time is displayed in-game when the NPC is on cooldown.

`citizens-check` If the plugin should check for Citizens on startup, useful for developers that don't want to install Citizens everytime.