## MAIN
```
~Help
[Aliases] ?, Help
[Effect] Shows a list of usable commands, or gives a detailed description of a command.
[Usage] ~Help <command{all}> <category{all}> <verbose(?v)>
[Level] -inf

~Hello
[Aliases] Hi, 👋, 'sup, Hey, Greetings, Welcome, Bye, Cya, Goodbye, Hello
[Effect] Sends a waving emoji. Useful for checking whether the bot is online.
[Usage] ~Hello 
[Level] 0

~Perms
[Aliases] ChangePerms, Perm, ChangePerm, Permissions, Perms
[Effect] Shows or changes a user's permission level.
[Usage] ~Perms <0:*users{self}> <1:level[]> <hide(?h)>
[Level] -inf

~EnabledCommands
[Aliases] EC, Enable, EnabledCommands
[Effect] Shows, enables, or disables a command category in the current channel.
[Usage] ~EnabledCommands <command{all}> <add(?e)> <remove(?d)> <list(?l)> <hide(?h)>
[Level] 0~3

~Prefix
[Aliases] ChangePrefix, Prefix
[Effect] Shows or changes the prefix for Miza's commands for this server.
[Usage] ~Prefix <prefix[]> <default(?d)>
[Level] 0~3

~Loop
[Aliases] For, Rep, While, Loop
[Effect] Loops a command.
[Usage] ~Loop <0:iterations> <1:command>
[Level] 1+

~Avatar
[Aliases] PFP, Icon, Avatar
[Effect] Sends a link to the avatar of a user or server.
[Usage] ~Avatar <*objects>
[Level] 0

~Info
[Aliases] UserInfo, ServerInfo, WhoIs, Profile, Info
[Effect] Shows information about the target user or server.
[Usage] ~Info <*objects> <verbose(?v)>
[Level] 0

~Activity
[Aliases] Recent, Log, Activity
[Effect] Shows recent Discord activity for the targeted user.
[Usage] ~Activity <user> <verbose(?v)>
[Level] 0

~Status
[Aliases] State, Ping, Status
[Effect] Shows the bot's current internal program state.
[Usage] ~Status 
[Level] 0

~Invite
[Aliases] OAuth, InviteBot, InviteLink, Invite
[Effect] Sends a link to Miza's homepage and invite code.
[Usage] ~Invite 
[Level] 0

~Reminder
[Aliases] Announcement, Announcements, Announce, RemindMe, Reminders, Remind, Reminder
[Effect] Sets a reminder for a certain date and time.
[Usage] ~Reminder <1:message> <0:time> <disable(?d)>
[Level] 0
```

## STRING
```
~Translate
[Aliases] TR, Translate
[Effect] Translates a string into another language.
[Usage] ~Translate <0:language> <1:string> <verbose(?v)> <papago(?p)>
[Level] 0

~Math
[Aliases] M, PY, Sympy, Plot, Calc, Math
[Effect] Evaluates a math formula.
[Usage] ~Math <function> <verbose(?v)> <rationalize(?r)>
[Level] 0

~Uni2Hex
[Aliases] U2H, HexEncode, Uni2Hex
[Effect] Converts unicode text to hexadecimal numbers.
[Usage] ~Uni2Hex <string>
[Level] 0

~Hex2Uni
[Aliases] H2U, HexDecode, Hex2Uni
[Effect] Converts hexadecimal numbers to unicode text.
[Usage] ~Hex2Uni <string>
[Level] 0

~ID2Time
[Aliases] I2T, CreateTime, Timestamp, ID2Time
[Effect] Converts a discord ID to its corresponding UTC time.
[Usage] ~ID2Time <string>
[Level] 0

~Time2ID
[Aliases] T2I, RTimestamp, Time2ID
[Effect] Converts a UTC time to its corresponding discord ID.
[Usage] ~Time2ID <string>
[Level] 0

~SHA256
[Aliases] SHA, SHA256
[Effect] Computes the SHA256 hash of a string.
[Usage] ~SHA256 <string>
[Level] 0

~Fancy
[Aliases] FancyText, Fancy
[Effect] Creates translations of a string using unicode fonts.
[Usage] ~Fancy <string>
[Level] 0

~Zalgo
[Aliases] ZalgoText, Zalgo
[Effect] Generates random combining accent symbols between characters in a string.
[Usage] ~Zalgo <string>
[Level] 0

~OwOify
[Aliases] UwU, OwO, UWUify, OwOify
[Effect] Applies the owo/uwu text filter to a string.
[Usage] ~OwOify <string> <aggressive(?a)> <basic(?b)>
[Level] 0

~AltCaps
[Aliases] AltCaps
[Effect] Alternates the capitalization on characters in a string.
[Usage] ~AltCaps <string>
[Level] 0

~Time
[Aliases] UTC, GMT, T, Time
[Effect] Shows the current time in a certain timezone.
[Usage] ~Time <offset_hours[0]>
[Level] 0

~TimeCalc
[Aliases] TimeDifference, TimeCalc
[Effect] Computes the difference between two times, or the Unix timestamp of a datetime string.
[Usage] ~TimeCalc <0:time1> <1:time2[0]>
[Level] 0

~Follow
[Aliases] follow_url, Redirect, Follow
[Effect] Follows a discord message link and/or finds URLs in a string.
[Usage] ~Follow 
[Level] 0

~Match
[Aliases] RE, RegEx, RexExp, GREP, Match
[Effect] matches two strings using Linux-style RegExp, or computes the match ratio of two strings.
[Usage] ~Match 
[Level] 0

~UrbanDictionary
[Aliases] Urban, UrbanDictionary
[Effect] Searches Urban Dictionary for an item.
[Usage] ~UrbanDictionary <string> <verbose(?v)>
[Level] 0
```

## ADMIN
```
~Purge
[Aliases] Del, Delete, Purge
[Effect] Deletes a number of messages from a certain user in current channel.
[Usage] ~Purge <1:*users{bot}{everyone(?a)}> <0:count[1]> <hide(?h)>
[Level] 3

~Ban
[Aliases] Bans, Unban, Ban
[Effect] Bans a user for a certain amount of time, with an optional reason.
[Usage] ~Ban <0:*users> <1:time[]> <2:reason[]> <hide(?h)> <debug(?z)>
[Level] 3+

~RoleGiver
[Aliases] Verifier, RoleGiver
[Effect] Adds an automated role giver to the current channel.
[Usage] ~RoleGiver <0:react_to[]> <1:role[]> <delete_messages(?x)> <disable(?d)>
[Level] 3+

~AutoRole
[Aliases] InstaRole, AutoRole
[Effect] Causes any new user joining the server to automatically gain the targeted role. Input multiple roles to create a randomized role giver.
[Usage] ~AutoRole <role[]> <disable(?d)> <update_all(?x)>
[Level] 3+

~RolePreserver
[Aliases] StickyRoles, RolePreserver
[Effect] Causes Miza to save roles for all users, and re-add them when they leave and rejoin.
[Usage] ~RolePreserver <enable(?e)> <disable(?d)>
[Level] 3+

~Lockdown
[Aliases] Lockdown
[Effect] Completely locks down the server by removing send message permissions for all users and revoking all invites.
[Usage] ~Lockdown 
[Level] inf

~SaveChannel
[Aliases] BackupChannel, DownloadChannel, SaveChannel
[Effect] Saves a number of messages in a channel, as well as their contents, to a .txt file.
[Usage] ~SaveChannel <0:channel{current}> <1:message_limit[4096]>
[Level] 3

~UserLog
[Aliases] MemberLog, UserLog
[Effect] Causes Miza to log user and member events from the server, in the current channel.
[Usage] ~UserLog <enable(?e)> <disable(?d)>
[Level] 3

~MessageLog
[Aliases] MessageLog
[Effect] Causes Miza to log message events from the server, in the current channel.
[Usage] ~MessageLog <enable(?e)> <disable(?d)>
[Level] 3

~FileLog
[Aliases] FileLog
[Effect] Causes Miza to log deleted files from the server, in the current channel.
[Usage] ~FileLog <enable(?e)> <disable(?d)>
[Level] 3
```

## VOICE
```
~Queue
[Aliases] P, Q, Play, Enqueue, Queue
[Effect] Shows the music queue, or plays a song in voice.
[Usage] ~Queue <*search_links[]> <verbose(?v)> <hide(?h)> <force(?f)> <budge(?b)> <debug(?z)>
[Level] 0

~Playlist
[Aliases] DefaultPlaylist, PL, Playlist
[Effect] Shows, appends, or removes from the default playlist.
[Usage] ~Playlist <search_link[]> <remove(?d)> <debug(?z)>
[Level] 0~2

~Connect
[Aliases] Summon, Join, DC, Disconnect, Leave, Move, Reconnect, Connect
[Effect] Summons the bot into a voice channel.
[Usage] ~Connect <channel{curr}(0)>
[Level] 0

~Skip
[Aliases] S, SK, CQ, Remove, Rem, ClearQueue, Clear, Skip
[Effect] Removes an entry or range of entries from the voice channel queue.
[Usage] ~Skip <0:queue_position[0]> <force(?f)> <vote(?v)> <hide(?h)>
[Level] 0~1

~Pause
[Aliases] Resume, Unpause, Stop, Pause
[Effect] Pauses, stops, or resumes audio playing.
[Usage] ~Pause <hide(?h)>
[Level] 0~1

~Seek
[Aliases] Replay, Seek
[Effect] Seeks to a position in the current audio file.
[Usage] ~Seek <position[0]> <hide(?h)>
[Level] 0~1

~Dump
[Aliases] Save, Load, Dump
[Effect] Saves or loads the currently playing audio queue state.
[Usage] ~Dump <data{attached_file}> <song_positions(?x)> <append(?a)> <hide(?h)>
[Level] 0~1

~AudioSettings
[Aliases] Volume, Speed, Pitch, Pan, BassBoost, Reverb, Compressor, Chorus, NightCore, Resample, LoopQueue, Repeat, ShuffleQueue, Quiet, Reset, Stay, AudioSettings
[Effect] Changes the current audio settings for this server.
[Usage] ~AudioSettings <value[]> <volume()(?v)> <speed(?s)> <pitch(?p)> <pan(?e)> <bassboost(?b)> <reverb(?r)> <compressor(?c)> <chorus(?u)> <nightcore(?n)> <loop(?l)> <repeat(?1)> <shuffle(?x)> <quiet(?q)> <stay(?t)> <disable_all(?d)> <hide(?h)>
[Level] 0~1

~Rotate
[Aliases] Jump, Rotate
[Effect] Rotates the queue to the left by a certain amount of steps.
[Usage] ~Rotate <position> <hide(?h)>
[Level] 0~1

~Shuffle
[Aliases] Shuffle
[Effect] Shuffles the audio queue.
[Usage] ~Shuffle <force(?f)> <hide(?h)>
[Level] 0~1

~Reverse
[Aliases] Reverse
[Effect] Reverses the audio queue direction.
[Usage] ~Reverse <hide(?h)>
[Level] 0~1

~Unmute
[Aliases] Unmuteall, Unmute
[Effect] Disables server mute for all members.
[Usage] ~Unmute <hide(?h)>
[Level] 3

~VoiceNuke
[Aliases] VoiceNuke
[Effect] Removes all users from voice channels in the current server.
[Usage] ~VoiceNuke <hide(?h)>
[Level] 3

~Player
[Aliases] NP, NowPlaying, Playing, Player
[Effect] Creates an auto-updating virtual audio player for the current server.
[Usage] ~Player <controllable(?c)> <disable(?d)> <show_debug(?z)>
[Level] 0~3

~Lyrics
[Aliases] SongLyrics, Lyrics
[Effect] Searches genius.com for lyrics of a song.
[Usage] ~Lyrics <0:search_link{queue}> <verbose(?v)>
[Level] 0

~Download
[Aliases] Search, YTDL, Youtube_DL, AF, AudioFilter, ConvertORG, Org2xm, Convert, Download
[Effect] Searches and/or downloads a song from a YouTube/SoundCloud query or audio file link.
[Usage] ~Download <0:search_link{queue}> <-1:out_format[ogg]> <apply_settings(?a)> <verbose_search(?v)> <show_debug(?z)>
[Level] 0
```

## IMAGE
```
~IMG
[Aliases] IMG
[Effect] Sends an image in the current chat from a list.
[Usage] ~IMG <tags[]> <url[]> <verbose(?v)> <random(?r)> <add(?a)> <delete(?d)> <hide(?h)> <debug(?z)>
[Level] 0~2

~React
[Aliases] AutoReact, React
[Effect] Causes Miza to automatically assign a reaction to messages containing the substring.
[Usage] ~React <0:react_to[]> <1:react_data[]> <disable(?d)> <debug(?z)>
[Level] 2

~CreateEmoji
[Aliases] EmojiCreate, EmojiCopy, CopyEmoji, Emoji, CreateEmoji
[Effect] Creates a custom emoji from a URL or attached file.
[Usage] ~CreateEmoji <1:name> <0:url{attached_file}>
[Level] 2

~Char2Emoj
[Aliases] C2E, Char2Emoj
[Effect] Makes emoji blocks using a string.
[Usage] ~Char2Emoj <0:string> <1:emoji_1> <2:emoji_2>
[Level] 0

~Saturate
[Aliases] Saturation, ImageSaturate, Saturate
[Effect] Changes colour saturation of supplied image.
[Usage] ~Saturate <0:url{attached_file}> <1:multiplier[2]>
[Level] 0

~Contrast
[Aliases] ImageContrast, Contrast
[Effect] Changes colour contrast of supplied image.
[Usage] ~Contrast <0:url{attached_file}> <1:multiplier[2]>
[Level] 0

~Brightness
[Aliases] Brighten, ImageBrightness, Brightness
[Effect] Changes colour brightness of supplied image.
[Usage] ~Brightness <0:url{attached_file}> <1:multiplier[2]>
[Level] 0

~Sharpness
[Aliases] Sharpen, ImageSharpness, Sharpness
[Effect] Changes colour sharpness of supplied image.
[Usage] ~Sharpness <0:url{attached_file}> <1:multiplier[2]>
[Level] 0

~HueShift
[Aliases] Hue, HueShift
[Effect] Changes colour hue of supplied image.
[Usage] ~HueShift <0:url{attached_file}> <1:adjustment[0.5]>
[Level] 0

~Colour
[Aliases] RGB, HSV, CMY, LAB, LUV, XYZ, Color, Colour
[Effect] Creates a 128x128 image filled with the target colour.
[Usage] ~Colour <Colour>
[Level] 0

~Rainbow
[Aliases] RainbowGIF, Rainbow
[Effect] Creates a .gif image from repeatedly hueshifting supplied image.
[Usage] ~Rainbow <0:url{attached_file}> <1:duration[2]>
[Level] 0

~CreateGIF
[Aliases] Animate, GIF, CreateGIF
[Effect] Combines multiple supplied images, and/or optionally a video, into an animated .gif image.
[Usage] ~CreateGIF <0*:urls{attached_files}> <-2:framerate_setting(?r)> <-1:framerate[16]>
[Level] 0

~Resize
[Aliases] ImageScale, Scale, Rescale, ImageResize, Resize
[Effect] Changes size of supplied image, using an optional scaling operation.
[Usage] ~Resize <0:url{attached_file}> <1:x_multiplier[0.5]> <2:y_multiplier[x]> <3:operation[auto](?l)>
[Level] 0

~Magik
[Aliases] ImageMagik, IMGMagik, Magik
[Effect] Applies the Magik filter to an image.
[Usage] ~Magik <0:url{attached_file}>
[Level] 0

~Fill
[Aliases] ImageFill, FillChannel, FillImage, Fill
[Effect] Fills an optional amount of channels in the target image with an optional value.
[Usage] ~Fill <0:url{attached_file}> <1*:channels(r)(g)(b)(c)(m)(y)(h)(s)(v)(a)> <-1:value[0]>
[Level] 0

~Blend
[Aliases] ImageBlend, ImageOP, Blend
[Effect] Combines the two supplied images, using an optional blend operation.
[Usage] ~Blend <0:url1{attached_file}> <1:url2{attached_file}> <2:operation[replace](?l)> <3:opacity[1]>
[Level] 0

~Cat
[Aliases] Cat
[Effect] Pulls a random image from thecatapi.com, api.alexflipnote.dev/cats, or cdn.nekos.life/meow, and embeds it.
[Usage] ~Cat <verbose(?v)>
[Level] 0

~Dog
[Aliases] Dog
[Effect] Pulls a random image from images.dog.ceo, api.alexflipnote.dev/dogs, or cdn.nekos.life/woof, and embeds it.
[Usage] ~Dog <verbose(?v)>
[Level] 0

~8Ball
[Aliases] 8Ball
[Effect] Pulls a random image from cdn.nekos.life/8ball, and embeds it.
[Usage] ~_8Ball 
[Level] 0
```

## GAME
```
~Text2048
[Aliases] 2048, Text2048
[Effect] Plays a game of 2048 using reactions.
[Usage] ~Text2048 <0*:dimension_sizes[4x4]> <1:dimension_count[2]> <special_tiles(?s)> <public(?p)> <insanity_mode(?i)> <easy_mode(?e)>
[Level] 0

~MimicConfig
[Aliases] PluralConfig, RPConfig, MimicConfig
[Effect] Modifies an existing webhook mimic's attributes.
[Usage] ~MimicConfig <0:mimic_id> <1:option(prefix)(name[])(avatar)(description)(gender)(birthday)> <2:new>
[Level] 0

~Mimic
[Aliases] RolePlay, Plural, RP, RPCreate, Mimic
[Effect] Spawns a webhook mimic with an optional username and icon URL, or lists all mimics with their respective prefixes.
[Usage] ~Mimic <0:prefix> <1:user[]> <1:name[]> <2:url[]> <disable(?d)> <debug(?z)>
[Level] 0

~MimicSend
[Aliases] RPSend, PluralSend, MimicSend
[Effect] Sends a message using a webhook mimic, to the target channel.
[Usage] ~MimicSend <0:mimic> <1:channel> <2:string>
[Level] 0
```

[Miscellaneous Commands](https://github.com/thomas-xin/Miza/wiki/Non-Standard-Commands)