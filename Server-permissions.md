# What permissions does Miza require?

## Typically if all of Miza's features are desired, the easiest and most convenient way is to simply assign her an Administrator role. However, we understand that this may not always be practical or necessary if she is only being used for a selection of features, so the following are listed below as a reference:

### Main bot (always required or will cause errors across every category)
- `View channels`
- `Send messages` (For obvious reasons)
- `Embed links` (Miza needs this to send embeds of any kind)
- `Add reactions` (Miza adds reactions to her own messages as small buttons occasionally)
- `Use external emojis` (Miza uses external emojis for progress bars and other animations)
- `Read message history` (Used for commands that involve message links or previous messages, initialising the message log, etc)

### Desirable perms (improves experience to have)
- `Manage webhooks` (allows Miza to stack multiple embeds in the same message when multiple people use commands at the same time, or a single user uses multiple commands at once. This can greatly speed up stacking embeds; for example, logging a role with 2000 members being removed will take well over half an hour for most bots, but with this permission Miza has a custom builtin feature to do it in under 2 minutes. Also used for other commands too, such as ~img, ~autoemoji and mimic)
- `Attach files` (Miza will automatically use her own file host if this is disabled, but file attachments are native to Discord and thus much more accessible)
- `Manage messages` (commands like ~purge obviously need to delete messages, but there are some less obvious cases, such as ~publish, ~autoemoji, ~mimic, ~say, ~img that function much better being able to delete the message from the user performing the command.
- `Send messages in Threads` (required for Miza to operate in threads)

### Music features
- `Connect`
- `Speak`
- `Use voice activity`
- `Move members` (helps Miza move herself out of VC if for whatever reason she gets stuck in there)
- `Manage channels` + `Manage roles` + `Mute members` + `Move members` (required for Miza to play audio in stage channels)

### Moderation features
- `Manage roles` (required for ~rolepreserver, ~rolegiver, ~roleselect, etc)
- `Manage emojis and stickers` (required for ~emoji and ~sticker)
- `View audit log` (required for more accurate user and message log, with respect to who performed the action)
- `Manage nicknames` (required for ~nickpreserver)
- `Ban members` (required for ~ban)
- `Manage threads` (required for ~threadpreserver)
- `Manage channels` (required for ~mute and ~lockdown)
- `Create invite` (used for adding the link to the response for ~invite and ~party; not the most useful feature but can still add functionality)