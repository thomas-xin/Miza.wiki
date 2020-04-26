## MAIN
```ini
~Help
[Aliases] ?, Help
[Effect] Shows a list of usable commands, or gives a detailed description of a command.

~Perms
[Aliases] ChangePerms, Perm, ChangePerm, Permissions, Perms
[Effect] Shows or changes a user's permission level.

~EnabledCommands
[Aliases] EC, Enable, EnabledCommands
[Effect] Shows, enables, or disables a command category in the current channel.

~Prefix
[Aliases] ChangePrefix, Prefix
[Effect] Shows or changes the prefix for Miza's commands for this server.

~Loop
[Aliases] For, Rep, Repeat, While, Loop
[Effect] Loops a command.

~Avatar
[Aliases] PFP, Icon, Avatar
[Effect] Sends a link to the avatar of a user or server.

~Info
[Aliases] UserInfo, ServerInfo, Info
[Effect] Shows information about the target user or server.

~Hello
[Aliases] Hi, Ping, 👋, 'sup, Hey, Greetings, Welcome, Bye, Cya, Goodbye, Hello
[Effect] Sends a waving emoji. Useful for checking whether the bot is online.

~Status
[Aliases] State, Status
[Effect] Shows the bot's current internal program state.

~Reminder
[Aliases] RemindMe, Reminders, Reminder
[Effect] Sets a reminder for a certain date and time.

~Announcement
[Aliases] Announce, Announcements, Announcement
[Effect] Sets an announcement in the current channel for a certain date and time.
```

## OWNER
```ini
~Restart
[Aliases] Shutdown, Restart
[Effect] Restarts or shuts down Miza.

~Execute
[Aliases] Exec, Eval, Execute
[Effect] Causes all messages in the current channel to be executed as python code on Miza. WARNING: DO NOT ALLOW UNTRUSTED USERS TO POST IN CHANNEL.

~Suspend
[Aliases] Block, Blacklist, Suspend
[Effect] Prevents a user from accessing Miza's commands. Overrides <perms>.
```

## STRING
```ini
~Translate
[Aliases] TR, Translate
[Effect] Translates a string into another language.

~Math
[Aliases] Python, PY, Sympy, M, Calc, Math
[Effect] Evaluates a math formula.

~Uni2Hex
[Aliases] U2H, Uni2Hex
[Effect] Converts unicode text to hexadecimal numbers.

~Hex2Uni
[Aliases] H2U, Hex2Uni
[Effect] Converts hexadecimal numbers to unicode text.

~ID2Time
[Aliases] I2T, ID2Time
[Effect] Converts a discord ID to its corresponding UTC time.

~Time2ID
[Aliases] T2I, Time2ID
[Effect] Converts a UTC time to its corresponding discord ID.

~UniFmt
[Aliases] Fancy, FancyText, UniFmt
[Effect] Creates a representation of a text string using unicode fonts.

~OwOify
[Aliases] OwO, OwOify
[Effect] owo-ifies text.

~Time
[Aliases] UTC, GMT, Time
[Effect] Shows the current time in a certain timezone.

~UrbanDictionary
[Aliases] Urban, UrbanDictionary
[Effect] Searches Urban Dictionary for an item.
```

## ADMIN
```ini
~Purge
[Aliases] Del, Delete, Purge
[Effect] Deletes a number of messages from a certain user in current channel.

~Ban
[Aliases] Bans, Unban, Ban
[Effect] Bans a user for a certain amount of time, with an optional reason.

~RoleGiver
[Aliases] Verifier, RoleGiver
[Effect] Adds an automated role giver to the current channel.

~AutoRole
[Aliases] InstaRole, AutoRole
[Effect] Causes any new user joining the server to automatically gain the targeted role.
Input multiple roles to create a randomized role giver.

~RolePreserver
[Aliases] StickyRoles, RolePreserver
[Effect] Causes Miza to save roles for all users, and re-add them when they leave and rejoin.

~Lockdown
[Aliases] Lockdown
[Effect] Completely locks down the server by removing send message permissions for all users and revoking all invites.

~SaveChannel
[Aliases] BackupChannel, DownloadChannel, SaveChannel
[Effect] Saves a number of messages in a channel, as well as their contents, to a .txt file.

~UserLog
[Aliases] UserLog
[Effect] Causes Miza to log user events from the server, in the current channel.

~MessageLog
[Aliases] MessageLog
[Effect] Causes Miza to log message events from the server, in the current channel.

~FileLog
[Aliases] FileLog
[Effect] Causes Miza to log deleted files from the server, in the current channel.
```

## VOICE
```ini
~Queue
[Aliases] Q, Play, P, Queue
[Effect] Shows the music queue, or plays a song in voice.

~Playlist
[Aliases] DefaultPlaylist, PL, Playlist
[Effect] Shows, appends, or removes from the default playlist.

~Connect
[Aliases] Summon, Join, DC, Disconnect, Move, Reconnect, Connect
[Effect] Summons the bot into a voice channel.

~Skip
[Aliases] Remove, Rem, S, SK, ClearQueue, Clear, CQ, Skip
[Effect] Removes an entry or range of entries from the voice channel queue.

~Pause
[Aliases] Resume, Unpause, Stop, Pause
[Effect] Pauses, stops, or resumes audio playing.

~Seek
[Aliases] Replay, Seek
[Effect] Seeks to a position in the current audio file.

~Dump
[Aliases] Save, Load, Dump
[Effect] Saves or loads the currently playing audio queue state.

~AudioSettings
[Aliases] Volume, Speed, Pitch, BassBoost, Reverb, Chorus, NightCore, Resample, LoopQueue, ShuffleQueue, Quiet, Reset, AudioSettings
[Effect] Changes the current audio settings for this server.

~Rotate
[Aliases] Jump, Rotate
[Effect] Rotates the queue to the left by a certain amount of steps.

~Shuffle
[Aliases] Shuffle
[Effect] Shuffles the audio queue.

~Reverse
[Aliases] Reverse
[Effect] Reverses the audio queue direction.

~Unmute
[Aliases] Unmuteall, Unmute
[Effect] Disables server mute for all members.

~Player
[Aliases] NP, NowPlaying, Playing, Player
[Effect] Creates an auto-updating virtual audio player for the current server.

~Lyrics
[Aliases] SongLyrics, Lyrics
[Effect] Searches genius.com for lyrics of a song.

~Download
[Aliases] Search, YTDL, Youtube_DL, Convert, Download
[Effect] Searches and/or downloads a song from a YouTube/SoundCloud query or link.
```

## NSFW
```ini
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

## IMAGE
```ini
~IMG
[Aliases] IMG
[Effect] Sends an image in the current chat from a list.

~React
[Aliases] AutoReact, React
[Effect] Causes Miza to automatically assign a reaction to messages containing the substring.

~Char2Emoj
[Aliases] C2E, Char2Emoj
[Effect] Makes emoji blocks using a string.

~Cat
[Aliases] Cat
[Effect] Pulls a random image from thecatapi.com or cdn.nekos.life/meow, and embeds it.

~Dog
[Aliases] Dog
[Effect] Pulls a random image from images.dog.ceo and embeds it.
```

## GAME
```ini
~Text2048
[Aliases] 2048, Text_2048, Text2048
[Effect] Plays a game of 2048 using reactions.

~Dogpile
[Aliases] Dogpile
[Effect] Causes Miza to automatically imitate users when 3+ of the same messages are posted in a row.

~MathQuiz
[Aliases] MathTest, MathQuiz
[Effect] Starts a math quiz in the current channel.

~MimicConfig
[Aliases] PluralConfig, RPConfig, MimicConfig
[Effect] Modifies an existing webhook mimic's attributes.

~Mimic
[Aliases] RolePlay, Plural, RP, RPCreate, Mimic
[Effect] Spawns a webhook mimic with an optional username and icon URL, or lists all mimics with their respective prefixes.

~RPSend
[Aliases] MimicSend, PluralSend, RPSend
[Effect] Sends a message using a webhook mimic, to the target channel.
```

## CAVE_STORY
```ini
~CS_org2xm
[Aliases] CS_o2x, Org2xm, Convert_org, CS_org2xm
[Effect] Converts a .org file to another file format.
[Usage] ~CS_org2xm <0:org_url{attached_file}> <2:wave_url[]> <1:out_format[xm]>
[Level] 0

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
```