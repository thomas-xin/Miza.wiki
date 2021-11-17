# Member list
Miza requires the member list of all servers she is currently in, for various commands as well as features, notably:
- User lookup for commands such as ~icon
- Detecting whether a member is in the server for moderation purposes, such as ~rolepreserver and ~autorole
- Finding a random user in the server for flavour text
- Detecting administrator roles on members to automatically allow moderation commands for them
- Detecting whether there are members in VC with Miza
- Moderation features such as ~memberlog

## Opting out
To opt out from Miza seeing you or other users in her member list, either remove Miza from the server, or leave the server if you are not an administrator. Miza will promptly remove you from her list of members for the server.

# Message content
Miza requires the data within messages being posted in servers, for the following features:
- Basic commands (Commands invoked through Miza's prefix (defaults to `~`), rather than slash commands (many commands still do not function correctly if invoked outside this).
- Commands with file attachments, or commands with a message link to a file attachment
- Moderation features such as ~messagelog
- Message relay features, such as ~crosspost

## Opting out
To opt out from Miza seeing your message content, one can perform either of the options for opting out of Miza's member list. Deleting the message or waiting up to 28 days will also work, upon which Miza will automatically wipe the cached messages from her database. Such message data will never be directly accessed, is encrypted in stasis, only to be used for the purposes listed above.

For any further questions or issues, as always, join the [support server](https://discord.gg/cbKQKAr)!