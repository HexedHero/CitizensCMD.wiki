# Current config.yml

```YAML
# Citizens CMD Plugin by Mateus Moreira
# @LichtHund
# Version ${project.version}
#
# Enables Checking for update.
check-updates: true
#
# Available languages EN, PT, BG, RO, NO, CH
lang: en
#
# The default npc cooldown in seconds
default-cooldown: 0
#
# When using a NPC with price, true means that to confirm the use the player needs to seek or press shift
shift-confirm: true
#
# Select cooldown display format, SHORT = 3m 3s | MEDIUM = 3 min 3 sec | FULL - 3 minutes 3 seconds
cooldown-time-display: MEDIUM
```

`check updates` - Can be true or false. If false it will not check for updates.  
_The high timings problem with this function from 1.2.2 has been fixed._

`lang` - Selects the language file to use. Currently supporting _English_, _Portuguese_, _Bulgarian_, _Romanian_, _Norwegian_ and _Chinese_.

`default-cooldown` - This will set the default cooldown to add to an NPC when doing the command `/npcmd add`, old commands added before you change this value will not have their cooldown changed.

`shift-confirm` - This is for the priced NPC's, if false to confirm a payment you only need to click, if true you'll need to shift click.

`cooldown-display` Changes how the time is displayed in-game when the NPC is on cooldown.