# MAIN
```ini
~Help
Aliases: ?
Effect: Shows a list of usable commands, or gives a detailed description of a command.
Usage: ~Help <command{all}> <category{all}> <verbose(?v)>
Level: [-inf]

~Perms
Aliases: ChangePerms, Perm, ChangePerm, Permissions
Effect: Shows or changes a user's permission level.
Usage: ~Perms <0:user{self}> <1:level[]> <hide(?h)>
Level: [-inf]

~EnabledCommands
Aliases: EC, Enable
Effect: Shows, enables, or disables a command category in the current channel.
Usage: ~EnabledCommands <command{all}> <add(?e)> <remove(?d)> <list(?l)> <hide(?h)>
Level: [0~3]

~Prefix
Aliases: ChangePrefix
Effect: Shows or changes the prefix for ⟨MIZA⟩'s commands for this server.
Usage: ~Prefix <prefix[]> <default(?d)>
Level: [0~3]

~Loop
Aliases: For, Rep, Repeat, While
Effect: Loops a command.
Usage: ~Loop <0:iterations> <1:command>
Level: [1+]

~Avatar
Aliases: PFP, Icon
Effect: Sends a link to the avatar of a user or server.
Usage: ~Avatar <user>
Level: [0]

~Info
Aliases: UserInfo, ServerInfo
Effect: Shows information about the target user or server.
Usage: ~Info <user> <verbose(?v)>
Level: [0]

~Hello
Aliases: Hi, Ping, 👋, 'sup, Hey, Greetings, Welcome, Bye, Cya, Goodbye
Effect: Sends a waving emoji. Useful for checking whether the bot is online.
Usage: ~Hello 
Level: [0]

~Status
Aliases: State
Effect: Shows the bot's current internal program state.
Usage: ~Status 
Level: [0]

~Reminder
Aliases: RemindMe, Reminders
Effect: Sets a reminder for a certain date and time.
Usage: ~Reminder <1:message> <0:time> <disable(?d)>
Level: [0]

~Announcement
Aliases: Announce, Announcements
Effect: Sets an announcement in the current channel for a certain date and time.
Usage: ~Announcement <1:message> <0:time> <disable(?d)>
Level: [2]
```

# OWNER
```ini
~Restart
Aliases: Shutdown
Effect: Restarts or shuts down ⟨MIZA⟩.
Usage: ~Restart 
Level: [nan]

~Execute
Aliases: Exec, Eval
Effect: Causes all messages in the current channel to be executed as python code on ⟨MIZA⟩. WARNING: DO NOT ALLOW UNTRUSTED USERS TO POST IN CHANNEL.
Usage: ~Execute <enable(?e)> <disable(?d)>
Level: [nan]

~Suspend
Aliases: Block, Blacklist
Effect: Prevents a user from accessing ⟨MIZA⟩'s commands. Overrides <perms>.
Usage: ~Suspend <0:user> <1:value[]>
Level: [nan]
```

# STRING
```ini
~Translate
Aliases: TR
Effect: Translates a string into another language.
Usage: ~Translate <0:language> <1:string> <verbose(?v)> <papago(?p)>
Level: [0]

~Math
Aliases: Python, PY, Sympy, M, Calc
Effect: Evaluates a math formula.
Usage: ~Math <function> <verbose(?v)> <rationalize(?r)>
Level: [0]

~Uni2Hex
Aliases: U2H
Effect: Converts unicode text to hexadecimal numbers.
Usage: ~Uni2Hex <string>
Level: [0]

~Hex2Uni
Aliases: H2U
Effect: Converts hexadecimal numbers to unicode text.
Usage: ~Hex2Uni <string>
Level: [0]

~ID2Time
Aliases: I2T
Effect: Converts a discord ID to its corresponding UTC time.
Usage: ~ID2Time <string>
Level: [0]

~Time2ID
Aliases: T2I
Effect: Converts a UTC time to its corresponding discord ID.
Usage: ~Time2ID <string>
Level: [0]

~UniFmt
Aliases: Fancy, FancyText
Effect: Creates a representation of a text string using unicode fonts.
Usage: ~UniFmt <0:font_id> <1:string>
Level: [0]

~OwOify
Aliases: OwO
Effect: owo-ifies text.
Usage: ~OwOify <string>
Level: [0]

~Time
Aliases: UTC, GMT
Effect: Shows the current time in a certain timezone.
Usage: ~Time <offset_hours[0]>
Level: [0]

~UrbanDictionary
Aliases: Urban
Effect: Searches Urban Dictionary for an item.
Usage: ~UrbanDictionary <string> <verbose(?v)>
Level: [0]
```

# ADMIN
```ini
~Purge
Aliases: Del, Delete
Effect: Deletes a number of messages from a certain user in current channel.
Usage: ~Purge <1:user{bot}(?a)> <0:count[1]> <hide(?h)>
Level: [3]

~Ban
Aliases: Bans, Unban
Effect: Bans a user for a certain amount of time, with an optional reason.
Usage: ~Ban <0:user> <1:time[]> <2:reason[]> <hide(?h)> <verbose(?v)>
Level: [3+]

~RoleGiver
Aliases: Verifier, AutoRole
Effect: Adds an automated role giver to the current channel.
Usage: ~RoleGiver <0:react_to[]> <1:role[]> <delete_messages(?x)> <disable(?d)>
Level: [3+]

~Lockdown
Aliases: 
Effect: Completely locks down the server by removing send message permissions for all users and revoking all invites.
Usage: ~Lockdown 
Level: [inf]

~SaveChannel
Aliases: BackupChannel, DownloadChannel
Effect: Saves a number of messages in a channel, as well as their contents, to a .txt file.
Usage: ~SaveChannel <0:channel{current}> <1:message_limit[4096]>
Level: [3]

~Dogpile
Aliases: 
Effect: Causes ⟨MIZA⟩ to automatically imitate users when 3+ of the same messages are posted in a row.
Usage: ~Dogpile <enable(?e)> <disable(?d)>
Level: [2]

~React
Aliases: AutoReact
Effect: Causes ⟨MIZA⟩ to automatically assign a reaction to messages containing the substring.
Usage: ~React <0:react_to[]> <1:react_data[]> <disable(?d)>
Level: [2]

~UserLog
Aliases: 
Effect: Causes ⟨MIZA⟩ to log user events from the server, in the current channel.
Usage: ~UserLog <enable(?e)> <disable(?d)>
Level: [3]

~MessageLog
Aliases: 
Effect: Causes ⟨MIZA⟩ to log message events from the server, in the current channel.
Usage: ~MessageLog <enable(?e)> <disable(?d)>
Level: [3]

~FileLog
Aliases: 
Effect: Causes ⟨MIZA⟩ to log deleted files from the server, in the current channel.
Usage: ~FileLog <enable(?e)> <disable(?d)>
Level: [3]
```

# NSFW
```ini
~Neko
Aliases: 
Effect: Pulls a random image from nekos.life and embeds it.
Usage: ~Neko <tags[neko]> <random(?r)> <verbose(?v)> <list(?l)>
Level: [0]

~Lewd
Aliases: nsfw
Effect: Pulls a random image from a search on Rule34 and e621, and embeds it.
Usage: ~Lewd <query> <verbose(?v)>
Level: [1]
```

# GAME
```ini
~Text2048
Aliases: 2048, Text_2048
Effect: Plays a game of 2048 using reactions.
Usage: ~Text2048 <board_size[4]>  <show_debug(?z)> <special_tiles(?s)> <public(?p)> <insanity_mode(?i)> <special_controls(?c)> <easy_mode(?e)>
Level: [0]

~MathQuiz
Aliases: MathTest
Effect: Starts a math quiz in the current channel.
Usage: ~MathQuiz <mode(easy)(hard)> <disable(?d)>
Level: [1]

~MimicConfig
Aliases: PluralConfig, RPConfig
Effect: Modifies an existing webhook mimic's attributes.
Usage: ~MimicConfig <0:mimic_id> <1:option(prefix)([name][username][nickname])([avatar][icon][url])([status][description])(gender)(birthday)> <2:new>
Level: [0]

~Mimic
Aliases: RolePlay, Plural, RP, RPCreate
Effect: Spawns a webhook mimic with an optional username and icon URL, or lists all mimics with their respective prefixes.
Usage: ~Mimic <0:prefix> <1:user[]> <1:name[]> <2:url[]> <disable(?d)>
Level: [0]

~RPSend
Aliases: MimicSend, PluralSend
Effect: Sends a message using a webhook mimic, to the target channel.
Usage: ~RPSend <0:mimic> <1:channel> <2:string>
Level: [0]
```

# VOICE
```ini
~Queue
Aliases: Q, Play, P
Effect: Shows the music queue, or plays a song in voice.
Usage: ~Queue <search_link[]> <verbose(?v)> <hide(?h)> <force(?f)>
Level: [0]

~Playlist
Aliases: DefaultPlaylist, PL
Effect: Shows, appends, or removes from the default playlist.
Usage: ~Playlist <search_link[]> <remove(?d)> <verbose(?v)>
Level: [0~2]

~Connect
Aliases: Summon, Join, DC, Disconnect, Move, Reconnect
Effect: Summons the bot into a voice channel.
Usage: ~Connect <channel{curr}(0)>
Level: [0]

~Skip
Aliases: Remove, Rem, S, SK, ClearQueue, Clear, CQ
Effect: Removes an entry or range of entries from the voice channel queue.
Usage: ~Skip <0:queue_position[0]> <force(?f)> <vote(?v)> <hide(?h)>
Level: [0~1]

~Pause
Aliases: Resume, Unpause, Stop
Effect: Pauses, stops, or resumes audio playing.
Usage: ~Pause <hide(?h)>
Level: [0~1]

~Seek
Aliases: 
Effect: Seeks to a position in the current audio file.
Usage: ~Seek <position[0]> <hide(?h)>
Level: [0~1]

~Dump
Aliases: Save, Load
Effect: Saves or loads the currently playing audio queue state.
Usage: ~Dump <data{attached_file}> <append(?a)> <hide(?h)>
Level: [0~1]

~AudioSettings
Aliases: Volume, Speed, Pitch, BassBoost, Reverb, Chorus, NightCore, LoopQueue, ShuffleQueue, Quiet
Effect: Changes the current audio settings for this server.
Usage: ~AudioSettings <value[]> <volume()(?v)> <speed(?s)> <pitch(?p)> <bassboost(?b)> <reverb(?r)> <chorus(?c)> <nightcore(?n)> <loop(?l)> <shuffle(?x)> <quiet(?q)> <disable_all(?d)> <hide(?h)>
Level: [0~1]

~Rotate
Aliases: Jump
Effect: Rotates the queue to the left by a certain amount of steps.
Usage: ~Rotate <position> <hide(?h)>
Level: [0~1]

~Shuffle
Aliases: 
Effect: Shuffles the audio queue.
Usage: ~Shuffle <hide(?h)>
Level: [0~1]

~Reverse
Aliases: 
Effect: Reverses the audio queue direction.
Usage: ~Reverse <hide(?h)>
Level: [0~1]

~Unmute
Aliases: Unmuteall
Effect: Disables server mute for all members.
Usage: ~Unmute <hide(?h)>
Level: [3]

~Player
Aliases: NP, NowPlaying, Playing
Effect: Creates an auto-updating virtual audio player for the current server.
Usage: ~Player <controllable(?c)> <disable(?d)> <show_debug(?z)>
Level: [0~3]

~Lyrics
Aliases: SongLyrics
Effect: Searches genius.com for lyrics of a song.
Usage: ~Lyrics <0:search_link{queue}> <verbose(?v)>
Level: [0]

~Download
Aliases: Search, YTDL, Youtube_DL, Convert
Effect: Searches and/or downloads a song from a YouTube/SoundCloud query or link.
Usage: ~Download <0:search_link{queue}> <-1:out_format[ogg]> <verbose(?v)> <show_debug(?z)>
Level: [0]
```

# CAVE_STORY
```ini
~CS_org2xm
Aliases: CS_o2x, Org2xm, Convert_org
Effect: Converts a .org file to another file format.
Usage: ~CS_org2xm <0:org_url{attached_file}> <2:wave_url[]> <1:out_format[xm]>
Level: [0]

~CS_mem2flag
Aliases: CS_m2f
Effect: Returns a sequence of Cave Story TSC commands to set a certain memory address to a certain value.
Usage: ~CS_mem2flag <0:address> <1:value[1]>
Level: [0]

~CS_hex2xml
Aliases: CS_h2x
Effect: Converts a given Cave Story hex patch to an xml file readable by Booster's Lab.
Usage: ~CS_hex2xml <hex_data>
Level: [0]

~CS_npc
Aliases: 
Effect: Searches the Cave Story NPC list for an NPC by name or ID.
Usage: ~CS_npc <query> <condensed(?c)>
Level: [0]

~CS_tsc
Aliases: 
Effect: Searches the Cave Story OOB flags list for a memory variable.
Usage: ~CS_tsc <query> <condensed(?c)>
Level: [0]

~CS_mod
Aliases: CS_search
Effect: Searches the Doukutsu Club and Cave Story Tribute Site Forums for an item.
Usage: ~CS_mod <query>
Level: [0]
```