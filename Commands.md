Note: The Command Wiki page has not been updated in a while, and has been deprecated. Use http://27.33.133.250:9801/mizatlas for an up-to-date and conveniently organized command help page.

## MAIN
```
~Help
[Aliases] ❓, ❔, ?, Help
[Effect] Shows a list of usable commands, or gives a detailed description of a command.
[Usage] ~Help <command{all}> <category{all}> <verbose(?v)>
[Level] 0

~Hello
[Aliases] 👋, Hi, 'sup, Hey, Greetings, Welcome, Bye, Cya, Goodbye, Hello
[Effect] Sends a waving emoji. Useful for checking whether the bot is online.
[Usage] ~Hello 
[Level] 0

~Perms
[Aliases] ChangePerms, Perm, ChangePerm, Permissions, Perms
[Effect] Shows or changes a user's permission level.
[Usage] ~Perms <0:*users{self}> <1:level[]> <hide(?h)> <default(?d)>
[Level] 0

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
[Aliases] 🔍, 🔎, UserInfo, ServerInfo, WhoIs, Info
[Effect] Shows information about the target user or server.
[Usage] ~Info <*objects> <verbose(?v)>
[Level] 0

~Profile
[Aliases] User, UserProfile, Profile
[Effect] Shows or edits a user profile on Miza.
[Usage] ~Profile <user[]> | <option(description)(timezone)(birthday)> <value[]> <delete(?d)>
[Level] 0

~Activity
[Aliases] Recent, Log, Activity
[Effect] Shows recent Discord activity for the targeted user.
[Usage] ~Activity <user> <verbose(?v)>
[Level] 0

~Status
[Aliases] State, Ping, Status
[Effect] Shows the bot's current internal program state.
[Usage] ~Status <enable(?e)> <disable(?d)>
[Level] 0

~Invite
[Aliases] OAuth, InviteBot, InviteLink, Invite
[Effect] Sends a link to Miza's homepage and invite code.
[Usage] ~Invite 
[Level] 0

~Reminder
[Aliases] Announcement, Announcements, Announce, RemindMe, Reminders, Remind, Reminder
[Effect] Sets a reminder for a certain date and time.
[Usage] ~Reminder <1:message> <0:time> <urgent(?u)> <disable(?d)>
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
[Aliases] 🔢, M, PY, Sympy, Plot, Calc, Math
[Effect] Evaluates a math formula.
[Usage] ~Math <function> <verbose(?v)> <rationalize(?r)> <show_variables(?l)> <clear_variables(?c)>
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
[Aliases] Chaos, ZalgoText, Zalgo
[Effect] Generates random combining accent symbols between characters in a string.
[Usage] ~Zalgo <string>
[Level] 0

~Format
[Aliases] FormatText, Format
[Effect] Creates neatly fomatted text using combining unicode characters.
[Usage] ~Format <string>
[Level] 0

~UnFancy
[Aliases] UnFormat, UnZalgo, UnFancy
[Effect] Removes unicode formatting and diacritic characters from inputted text.
[Usage] ~UnFancy <string>
[Level] 0

~OwOify
[Aliases] UwU, OwO, UwUify, OwOify
[Effect] Applies the owo/uwu text filter to a string.
[Usage] ~OwOify <string> <aggressive(?a)> <basic(?b)>
[Level] 0

~AltCaps
[Aliases] AltCaps
[Effect] Alternates the capitalization on characters in a string.
[Usage] ~AltCaps <string>
[Level] 0

~Char2Emoj
[Aliases] C2E, Char2Emoj
[Effect] Makes emoji blocks using a string.
[Usage] ~Char2Emoj <0:string> <1:emoji_1> <2:emoji_2>
[Level] 0

~Time
[Aliases] 🕰️, ⏰, ⏲️, UTC, GMT, T, Time
[Effect] Shows the current time at a certain GMT/UTC offset, or the current time for a user.
[Usage] ~Time <offset_hours[0]> | <user[]>
[Level] 0

~Timezone
[Aliases] Timezone
[Effect] Shows the current time in a certain timezone.
[Usage] ~Timezone <timezone> <list(?l)>
[Level] 0

~TimeCalc
[Aliases] TimeDifference, TimeCalc
[Effect] Computes the difference between two times, or the Unix timestamp of a datetime string.
[Usage] ~TimeCalc <0:time1> | <1:time2[0]>
[Level] 0

~Follow
[Aliases] 🚶, follow_url, Redirect, Follow
[Effect] Follows a discord message link and/or finds URLs in a string.
[Usage] ~Follow 
[Level] 0

~Match
[Aliases] RE, RegEx, RexExp, GREP, Match
[Effect] matches two strings using Linux-style RegExp, or computes the match ratio of two strings.
[Usage] ~Match 
[Level] 0

~Ask
[Aliases] Ask
[Effect] Ask me any question, and I'll answer it!
[Usage] ~Ask <string>
[Level] 0

~UrbanDictionary
[Aliases] 📖, Urban, UrbanDictionary
[Effect] Searches Urban Dictionary for an item.
[Usage] ~UrbanDictionary <string> <verbose(?v)>
[Level] 0
```

## ADMIN
```
~Purge
[Aliases] 🗑, Del, Delete, Purge_Range, Purge
[Effect] Deletes a number of messages from a certain user in current channel.
[Usage] ~Purge <1:*users{bot}{everyone(?a)}> <0:count[1]> <ignore(?i)> <range(?r)> <hide(?h)>
[Level] 3

~Mute
[Aliases] 🔇, Revoke, Silence, UnMute, Mute
[Effect] Mutes a user for a certain amount of time, with an optional reason.
[Usage] ~Mute <0:*users> <1:time[]> <2:reason[]> <hide(?h)> <debug(?z)>
[Level] 3+

~Ban
[Aliases] 🔨, Bans, Unban, Ban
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
[Aliases] 🕵️, StickyRoles, RolePreserver
[Effect] Causes Miza to save roles for all users, and re-add them when they leave and rejoin.
[Usage] ~RolePreserver <enable(?e)> <disable(?d)>
[Level] 3+

~Lockdown
[Aliases] 🔒, ☣️, Lockdown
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
[Aliases] ▶️, P, Q, Play, Enqueue, Queue
[Effect] Shows the music queue, or plays a song in voice.
[Usage] ~Queue <*search_links[]> <verbose(?v)> <hide(?h)> <force(?f)> <budge(?b)> <debug(?z)>
[Level] 0

~Playlist
[Aliases] DefaultPlaylist, PL, Playlist
[Effect] Shows, appends, or removes from the default playlist.
[Usage] ~Playlist <search_link[]> <remove(?d)> <debug(?z)>
[Level] 0~2

~Connect
[Aliases] 📲, 🎤, 🎵, 🎶, 📴, 📛, Summon, Join, DC, Disconnect, Leave, Move, Reconnect, Connect
[Effect] Summons the bot into a voice channel.
[Usage] ~Connect <channel{curr}(0)>
[Level] 0

~Skip
[Aliases] ⏭, 🚫, S, SK, CQ, Remove, Rem, ClearQueue, Clear, Skip
[Effect] Removes an entry or range of entries from the voice channel queue.
[Usage] ~Skip <0:queue_position[0]> <force(?f)> <vote(?v)> <hide(?h)>
[Level] 0~1

~Pause
[Aliases] ⏸️, ⏯️, Resume, Unpause, Stop, Pause
[Effect] Pauses, stops, or resumes audio playing.
[Usage] ~Pause <hide(?h)>
[Level] 0~1

~Seek
[Aliases] ↔️, Replay, Seek
[Effect] Seeks to a position in the current audio file.
[Usage] ~Seek <position[0]> <hide(?h)>
[Level] 0~1

~Dump
[Aliases] Save, Load, Dump
[Effect] Saves or loads the currently playing audio queue state.
[Usage] ~Dump <data{attached_file}> <song_positions(?x)> <append(?a)> <hide(?h)>
[Level] 0~1

~AudioSettings
[Aliases] Volume, Speed, Pitch, Pan, BassBoost, Reverb, Compressor, Chorus, NightCore, Resample, Bitrate, LoopQueue, Repeat, ShuffleQueue, Quiet, Stay, Reset, AudioSettings
[Effect] Changes the current audio settings for this server.
[Usage] ~AudioSettings <value[]> <volume()(?v)> <speed(?s)> <pitch(?p)> <pan(?e)> <bassboost(?b)> <reverb(?r)> <compressor(?c)> <chorus(?u)> <nightcore(?n)> <bitrate(?i)> <loop(?l)> <repeat(?1)> <shuffle(?x)> <quiet(?q)> <stay(?t)> <force_permanent(?f)> <disable_all(?d)> <hide(?h)>
[Level] 0~2

~Rotate
[Aliases] 🔄, Jump, Rotate
[Effect] Rotates the queue to the left by a certain amount of steps.
[Usage] ~Rotate <position> <hide(?h)>
[Level] 0~1

~Shuffle
[Aliases] 🔀, Shuffle
[Effect] Shuffles the audio queue.
[Usage] ~Shuffle <force(?f)> <hide(?h)>
[Level] 0~1

~Reverse
[Aliases] Reverse
[Effect] Reverses the audio queue direction.
[Usage] ~Reverse <hide(?h)>
[Level] 0~1

~UnmuteAll
[Aliases] UnmuteAll
[Effect] Disables server mute/deafen for all members.
[Usage] ~UnmuteAll <hide(?h)>
[Level] 3

~VoiceNuke
[Aliases] ☢️, VoiceNuke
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
[Aliases] 📥, Search, YTDL, Youtube_DL, AF, AudioFilter, Trim, ConvertORG, Org2xm, Convert, Download
[Effect] Searches and/or downloads a song from a YouTube/SoundCloud query or audio file link.
[Usage] ~Download <0:search_link{queue}> <trim(?t)> <-3:trim_start[-]> <-2:trim_end[-]> <-1:out_format[ogg]> <apply_settings(?a)> <verbose_search(?v)> <show_debug(?z)>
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

~Blur
[Aliases] Gaussian, GaussianBlur, Blur
[Effect] Applies Gaussian Blur to supplied image.
[Usage] ~Blur <0:url{attached_file}> <1:radius[8]>
[Level] 0

~ColourDeficiency
[Aliases] ColorBlind, ColourBlind, ColorBlindness, ColourBlindness, ColorDeficiency, ColourDeficiency
[Effect] Applies a colourblindness filter to the target image.
[Usage] ~ColourDeficiency <0:url{attached_file}> <type[deuteranomaly]> <1:ratio[0.9]>
[Level] 0

~RemoveMatte
[Aliases] RemoveColor, RemoveColour, RemoveMatte
[Effect] Removes a colour from the supplied image.
[Usage] ~RemoveMatte <0:url{attached_file}> <colour[255, 255, 255]>
[Level] 0

~Invert
[Aliases] Negate, Invert
[Effect] Inverts supplied image.
[Usage] ~Invert <0:url{attached_file}>
[Level] 0

~GreyScale
[Aliases] GrayScale, GreyScale
[Effect] Greyscales supplied image.
[Usage] ~GreyScale <0:url{attached_file}>
[Level] 0

~Magik
[Aliases] Magik
[Effect] Applies the Magik image filter to supplied image.
[Usage] ~Magik <0:url{attached_file}> <cell_size[7]>
[Level] 0

~Colour
[Aliases] RGB, HSV, CMY, LAB, LUV, XYZ, Color, Colour
[Effect] Creates a 128x128 image filled with the target colour.
[Usage] ~Colour <Colour>
[Level] 0

~Average
[Aliases] AverageColour, Average
[Effect] Computes the average pixel colour in RGB for the supplied image.
[Usage] ~Average <url{attached_file}>
[Level] 0

~Rainbow
[Aliases] RainbowGIF, Rainbow
[Effect] Creates a .gif image from repeatedly hueshifting supplied image.
[Usage] ~Rainbow <0:url{attached_file}> <1:duration[2]>
[Level] 0

~Spin
[Aliases] SpinGIF, Spin
[Effect] Creates a .gif image from repeatedly rotating supplied image.
[Usage] ~Spin <0:url{attached_file}> <1:duration[2]>
[Level] 0

~GMagik
[Aliases] MagikGIF, GMagik
[Effect] Repeatedly applies the Magik image filter to supplied image.
[Usage] ~GMagik <0:url{attached_file}> <cell_size[7]>
[Level] 0

~Liquefy
[Aliases] LiquidGIF, Liquefy
[Effect] Repeatedly applies slight distortion to supplied image.
[Usage] ~Liquefy <0:url{attached_file}> <cell_size[12]>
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

~Fill
[Aliases] ImageFill, FillChannel, FillImage, Fill
[Effect] Fills an optional amount of channels in the target image with an optional value.
[Usage] ~Fill <0:url{attached_file}> <1*:channels(r)(g)(b)(c)(m)(y)(h)(s)(v)(a)> <-1:value[0]>
[Level] 0

~Blend
[Aliases] ImageBlend, ImageOP, Blend
[Effect] Combines the two supplied images, using an optional blend operation.
[Usage] ~Blend <0:url1{attached_file}> <1:url2{attached_file}> <2:operation[blend](?l)> <3:opacity[0.5][1]>
[Level] 0

~Cat
[Aliases] 🐱, Meow, Cat
[Effect] Pulls a random image from thecatapi.com, api.alexflipnote.dev/cats, or cdn.nekos.life/meow, and embeds it.
[Usage] ~Cat <verbose(?v)>
[Level] 0

~Dog
[Aliases] 🐶, Woof, Dog
[Effect] Pulls a random image from images.dog.ceo, api.alexflipnote.dev/dogs, or cdn.nekos.life/woof, and embeds it.
[Usage] ~Dog <verbose(?v)>
[Level] 0

~8Ball
[Aliases] 🎱, 8Ball
[Effect] Pulls a random image from cdn.nekos.life/8ball, and embeds it.
[Usage] ~_8Ball <verbose(?v)>
[Level] 0
```

## FUN
```
~Text2048
[Aliases] 2048, 🎮, Text2048
[Effect] Plays a game of 2048 using reactions. Gained points are rewarded as gold.
[Usage] ~Text2048 <0*:dimension_sizes[4x4]> <1:dimension_count[2]> <special_tiles(?s)> <public(?p)> <insanity_mode(?i)> <easy_mode(?e)>
[Level] 0

~SlotMachine
[Aliases] Slots, SlotMachine
[Effect] Plays a slot machine game. Costs gold to play, can yield gold and diamonds.
[Usage] ~SlotMachine <bet[100]> <skip_animation(?s)>
[Level] 0

~Pay
[Aliases] GiveCoins, GiveGold, Pay
[Effect] Pays a specified amount of coins to the target user.
[Usage] ~Pay <0:user> <1:amount[1]>
[Level] 0

~Dogpile
[Aliases] Dogpile
[Effect] Causes Miza to automatically imitate users when 3+ of the same messages are posted in a row. Grants XP and gold when triggered.
[Usage] ~Dogpile <enable(?e)> <disable(?d)>
[Level] 2

~Daily
[Aliases] Quests, Quest, Tasks, Challenges, Dailies, Daily
[Effect] Shows your list of daily quests.
[Usage] ~Daily 
[Level] 0

~Wallet
[Aliases] Bal, Balance, Wallet
[Effect] Shows the target users' wallet.
[Usage] ~Wallet <*objects>
[Level] 0

~Shop
[Aliases] Shop
[Effect] Displays the shop system, or purchases an item.
[Usage] ~Shop <item[]>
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

~muffin
[Aliases] muffins, 🧁, muffin
[Effect] Muffin time! What more is there to say? :D
[Usage] ~muffin 
[Level] 0
```

[Miscellaneous Commands](https://github.com/thomas-xin/Miza/wiki/Non-Standard-Commands)