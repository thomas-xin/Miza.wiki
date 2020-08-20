## OWNER
```
~Restart
[Aliases] Shutdown, Reload, Unload, Reboot, Restart
[Effect] Restarts, reloads, or shuts down Miza, with an optional delay.
[Usage] ~Restart 
[Level] nan

~Execute
[Aliases] Exec, Eval, Execute
[Effect] Causes all messages by the bot owner in the current channel to be executed as python code on Miza.
[Usage] ~Execute <type> <enable(?e)> <disable(?d)>
[Level] nan

~DownloadServer
[Aliases] SaveServer, ServerDownload, DownloadServer
[Effect] Downloads all posted messages in the target server into a sequence of .txt files.
[Usage] ~DownloadServer <server_id(curr)>
[Level] nan

~Trust
[Aliases] Untrust, Trust
[Effect] Adds or removes a server from the bot's trusted server list.
[Usage] ~Trust <server_id(curr)(?a)> <enable(?e)> <disable(?d)>
[Level] nan

~Suspend
[Aliases] Block, Blacklist, Suspend
[Effect] Prevents a user from accessing Miza's commands. Overrides <perms>.
[Usage] ~Suspend <0:user> <1:value[]>
[Level] nan
```

## MISC
```
~CS_mem2flag
[Aliases] CS_m2f, CS_mem2flag
[Effect] Returns a sequence of Cave Story TSC commands to set a certain memory address to a certain value.
[Usage] ~CS_mem2flag <0:address> <1:value[1]>
[Level] 0

~CS_hex2xml
[Aliases] CS_h2x, CS_hex2xml
[Effect] Converts a given Cave Story hex patch to an xml file readable by Booster's Lab.
[Usage] ~CS_hex2xml <hex_data>
[Level] 0

~CS_npc
[Aliases] CS_npc
[Effect] Searches the Cave Story NPC list for an NPC by name or ID.
[Usage] ~CS_npc <query> <condensed(?c)>
[Level] 0

~CS_tsc
[Aliases] CS_tsc
[Effect] Searches the Cave Story OOB flags list for a memory variable.
[Usage] ~CS_tsc <query> <condensed(?c)>
[Level] 0

~CS_mod
[Aliases] CS_search, CS_mod
[Effect] Searches the Doukutsu Club and Cave Story Tribute Site Forums for an item.
[Usage] ~CS_mod <query>
[Level] 0

~Dogpile
[Aliases] Dogpile
[Effect] Causes Miza to automatically imitate users when 3+ of the same messages are posted in a row.
[Usage] ~Dogpile <enable(?e)> <disable(?d)>
[Level] 2

~MathQuiz
[Aliases] MathTest, MathQuiz
[Effect] Starts a math quiz in the current channel.
[Usage] ~MathQuiz <mode(easy)(hard)> <disable(?d)>
[Level] 1

~DeviantArt
[Aliases] DeviantArt
[Effect] Subscribes to a DeviantArt Gallery, reposting links to all new posts.
[Usage] ~DeviantArt <reversed(?r)> <disable(?d)>
[Level] 2
```

## NSFW
```
~Neko
[Aliases] Neko
[Effect] Pulls a random image from nekos.life and embeds it.
[Usage] ~Neko <tags[neko]> <random(?r)> <verbose(?v)> <list(?l)>
[Level] 0

~Lewd
[Aliases] nsfw, Lewd
[Effect] Pulls a random image from a search on Rule34 and e621, and embeds it.
[Usage] ~Lewd <query> <verbose(?v)>
[Level] 1
```

[Standard Commands](https://github.com/thomas-xin/Miza/wiki/Commands)