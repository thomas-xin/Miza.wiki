# MAIN
```xml
~help
Aliases: ['?', 'help']
Effect: Shows a list of usable commands, or gives a detailed description of a command.
Usage: ~help <command{all}> <category{all}> <verbose(?v)>
Required permission level: -𝐢𝐧𝐟
```
```xml
~perms
Aliases: ['changePerms', 'perm', 'changePerm', 'perms']
Effect: Shows or changes a user's permission level.
Usage: ~perms <0:user{self}> <1:level{curr}> <hide(?h)>
Required permission level: -𝐢𝐧𝐟
```
```xml
~enableCommand
Aliases: ['ec', 'enable', 'enableCommand']
Effect: Shows, enables, or disables a command category in the current channel.
Usage: ~enableCommand <command{all}> <enable(?e)> <disable(?d)> <list(?l)> <hide(?h)>
Required permission level: 𝟎
```
```xml
~restart
Aliases: ['shutdown', 'restart']
Effect: Restarts or shuts down the bot.
Usage: ~restart 
Required permission level: 𝐢𝐧𝐟
```
```xml
~suspend
Aliases: ['block', 'blacklist', 'suspend']
Effect: Prevents a user from accessing the bot's commands. Overrides <perms>.
Usage: ~suspend <0:user> <1:value[]>
Required permission level: 𝐧𝐚𝐧
```
```xml
~prefix
Aliases: ['changePrefix', 'prefix']
Effect: Shows or changes the prefix for commands for this server.
Usage: ~prefix <prefix[]>
Required permission level: 𝟎
```
```xml
~loop
Aliases: ['for', 'rep', 'repeat', 'while', 'loop']
Effect: Loops a command.
Usage: ~loop <0:iterations> <1:command> <hide(?h)>
Required permission level: 𝟏
```
```xml
~info
Aliases: ['userInfo', 'info']
Effect: Shows information about the target user or server.
Usage: ~info <user> <verbose(?v)>
Required permission level: 𝟎
```
```xml
~status
Aliases: ['state', 'status']
Effect: Shows the bot's current program state.
Usage: ~status 
Required permission level: 𝟎
```

# ADMIN
```xml
~purge
Aliases: ['del', 'delete', 'purge']
Effect: Deletes a number of messages from a certain user in current channel.
Usage: ~purge <1:user{bot}(?a)> <0:count[1]> <hide(?h)>
Required permission level: 𝟏
```
```xml
~ban
Aliases: ['bans', 'unban', 'ban']
Effect: Bans a user for a certain amount of hours, with an optional reason.
Usage: ~ban <0:user> <1:hours[]> <2:reason[]> <hide(?h)> <verbose(?v)>
Required permission level: 𝟑
```
```xml
~roleGiver
Aliases: ['verifier', 'roleGiver']
Effect: Adds an automated role giver to the current channel.
Usage: ~roleGiver <0:react_to[]> <1:role[]> <1:perm[]> <disable(?d)> <remover(?r)>
Required permission level: 𝟑
```
```xml
~defaultPerms
Aliases: ['defaultPerm', 'defaultPerms']
Effect: Sets the default bot permission levels for all users in current server.
Usage: ~defaultPerms <level[]>
Required permission level: 𝟑
```
```xml
~rainbowRole
Aliases: ['colourRole', 'rainbowRole']
Effect: Causes target role to randomly change colour.
Usage: ~rainbowRole <0:role[]> <mim_delay[12]> <disable(?d)>
Required permission level: 𝟑
```
```xml
~dogpile
Aliases: ['dogpile']
Effect: Causes Miza to automatically imitate users when 3+ of the same messages are posted in a row.
Usage: ~dogpile <enable(?e)> <disable(?d)>
Required permission level: 𝟑
```
```xml
~react
Aliases: ['autoreact', 'react']
Effect: Causes Miza to automatically assign a reaction to messages containing the substring.
Usage: ~react <0:react_to[]> <1:react_data[]> <disable(?d)>
Required permission level: 𝟑
```
```xml
~messageLog
Aliases: ['messageLog']
Effect: Causes Miza to log message events into the current channel.
Usage: ~messageLog <enable(?e)> <disable(?d)>
Required permission level: 𝟑
```

# STRING
```xml
~math
Aliases: ['python', 'py', 'sympy', 'm', 'math']
Effect: Evaluates a math formula.
Usage: ~math <function> <verbose(?v)> <rationalize(?r)>
Required permission level: 𝟎
```
```xml
~uni2hex
Aliases: ['u2h', 'uni2hex']
Effect: Converts unicode text to hexadecimal numbers.
Usage: ~uni2hex <string>
Required permission level: 𝟎
```
```xml
~hex2uni
Aliases: ['h2u', 'hex2uni']
Effect: Converts hexadecimal numbers to unicode text.
Usage: ~hex2uni <string>
Required permission level: 𝟎
```
```xml
~uniFmt
Aliases: ['fancy', 'fancyText', 'uniFmt']
Effect: Creates a representation of a text string using unicode fonts.
Usage: ~uniFmt <0:font_id> <1:string>
Required permission level: 𝟎
```
```xml
~translate
Aliases: ['tr', 'translate']
Effect: Translates a string into another language.
Usage: ~translate <0:language> <1:string> <verbose(?v)> <google(?g)>
Required permission level: 𝟎
```

# IMAGE
```xml
~img
Aliases: ['img']
Effect: Sends an image in the current chat from a list.
Usage: ~img <tags[]> <url[]> <verbose(?v)> <random(?r)> <enable(?e)> <disable(?d)> <hide(?h)>
Required permission level: 𝟎
```
```xml
~char2emoj
Aliases: ['c2e', 'char2emoj']
Effect: Makes emoji blocks using a string.
Usage: ~char2emoj <0:string> <1:emoji_1> <2:emoji_2>
Required permission level: 𝟎
```
```xml
~owoify
Aliases: ['owo', 'owoify']
Effect: owo-ifies text.
Usage: ~owoify <string>
Required permission level: 𝟎
```

# NSFW
```xml
~neko
Aliases: ['neko']
Effect: Pulls a random image from nekos.life and embeds it.
Usage: ~neko <tags[neko]> <random(?r)> <verbose(?v)> <list(?l)>
Required permission level: 𝟏
```
```xml
~lewd
Aliases: ['nsfw', 'lewd']
Effect: Pulls a random image from a search on Rule34 and e621, and embeds it.
Usage: ~lewd <query> <verbose(?v)>
Required permission level: 𝟏
```

# GAME
```xml
~text2048
Aliases: ['2048', 'text_2048', 'text2048']
Effect: Plays a game of 2048 using reactions.
Usage: ~text2048 <board_size[4]> <verbose(?v)> <special_tiles(?s)> <public(?p)> <insanity_mode(?i)> <special_controls(?c)> <easy_mode(?e)>
Required permission level: 𝟎
```

# VOICE
```xml
~queue
Aliases: ['q', 'play', 'playing', 'np', 'p', 'queue']
Effect: Shows the music queue, or plays a song in voice.
Usage: ~queue <link[]> <verbose(?v)> <hide(?h)>
Required permission level: 𝟎
```
```xml
~playlist
Aliases: ['defaultplaylist', 'pl', 'playlist']
Effect: Shows, appends, or removes from the default playlist.
Usage: ~playlist <link[]> <remove(?d)> <verbose(?v)>
Required permission level: 𝟎
```
```xml
~join
Aliases: ['summon', 'connect', 'join']
Effect: Summons the bot into a voice channel.
Usage: ~join 
Required permission level: 𝟎
```
```xml
~leave
Aliases: ['quit', 'dc', 'disconnect', 'leave']
Effect: Leaves a voice channel.
Usage: ~leave 
Required permission level: 𝟏
```
```xml
~remove
Aliases: ['rem', 'skip', 's', 'remove']
Effect: Removes an entry from the voice channel queue.
Usage: ~remove <0:queue_position[0]> <force(?f)> <vote(?v)> <hide(?h)>
Required permission level: 𝟎
```
```xml
~pause
Aliases: ['resume', 'unpause', 'stop', 'pause']
Effect: Pauses or resumes audio playing.
Usage: ~pause 
Required permission level: 𝟏
```
```xml
~seek
Aliases: ['seek']
Effect: Seeks to a position in the current audio file.
Usage: ~seek <position[0]>
Required permission level: 𝟏
```
```xml
~dump
Aliases: ['dump']
Effect: Dumps or loads the currently playing audio queue state.
Usage: ~dump <data{attached_file}> <append(?a)> <hide(?h)>
Required permission level: 𝟏
```
```xml
~volume
Aliases: ['vol', 'audio', 'v', 'opt', 'set', 'volume']
Effect: Changes the current audio settings for this server.
Usage: ~volume <value[]> <volume()(?v)> <speed(?s)> <pitch(?p)> <bassboost(?b)> <reverb(?r)> <chorus(?c)> <loop(?l)> <shuffle(?x)> <quiet(?q)> <disable_all(?d)>
Required permission level: 𝟎
```
```xml
~randomize
Aliases: ['shuffle', 'randomize']
Effect: Shuffles the audio queue.
Usage: ~randomize 
Required permission level: 𝟏
```
```xml
~unmute
Aliases: ['unmuteall', 'unmute']
Effect: Disables server mute for all members.
Usage: ~unmute 
Required permission level: 𝟐
```
```xml
~player
Aliases: ['player']
Effect: Creates an auto-updating virtual audio player for the current server.
Usage: ~player <verbose(?v)> <controllable(?c)> <disable(?d)>
Required permission level: 𝟎
```

# CAVE_STORY
```xml
~cs_org2xm
Aliases: ['org2xm', 'convert_org', 'cs_org2xm']
Effect: Converts a .org file to another file format.
Usage: ~cs_org2xm <0:org_url{attached_file}> <2:wave_url[]> <1:out_format[xm]>
Required permission level: 𝟎
```
```xml
~cs_mem2flag
Aliases: ['cs_m2f', 'cs_mem2flag']
Effect: Returns a sequence of Cave Story TSC commands to set a certain memory address to a certain value.
Usage: ~cs_mem2flag <0:address> <1:value[1]>
Required permission level: 𝟎
```
```xml
~cs_hex2xml
Aliases: ['cs_h2x', 'cs_hex2xml']
Effect: Converts a given Cave Story hex patch to an xml file readable by Booster's Lab.
Usage: ~cs_hex2xml <hex_data>
Required permission level: 𝟎
```
```xml
~cs_npc
Aliases: ['cs_npc']
Effect: Searches the Cave Story NPC list for an NPC by name or ID.
Usage: ~cs_npc <query>
Required permission level: 𝟎
```
```xml
~cs_tsc
Aliases: ['cs_tsc']
Effect: Searches the Cave Story OOB flags list for a memory variable.
Usage: ~cs_tsc <query>
Required permission level: 𝟎
```
```xml
~cs_mod
Aliases: ['cs_search', 'cs_mod']
Effect: Searches the Doukutsu Club and Cave Story Tribute Site Forums for an item.
Usage: ~cs_mod <query>
Required permission level: 𝟎
```