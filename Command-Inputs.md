## Miza's command inputs are structured as command-line arguments.

Each command includes a *schema*, instructions for structuring and organising inputs.<br />
Inputs are documented as `<name:type>`, where *name* represents the argument's name, and *type* represents expected [data type](https://wikipedia.org/wiki/Data_type). Where possible, commands are interpreted case-insensitive.<br />
Arguments are interpreted from message content or slash command input in the following priority:
- Quoted strings (e.g. `"Hello World"`, `'this *is* "a" single argument'`)
- Space separators (e.g. ``"here" are 'five' `separate` arguments``)
- Keywords (e.g. `--input 123`)
- Enums and booleans (e.g. `--disable`)
- All other unmatched text (e.g. `123456`, `test`, `!@#$%^&*`, ``"invalid`quotes'``, `https://cdn.discordapp.com/attachments/`)

When interpreting which parameter any given argument fits in, the priority is *keyword*, *data type*, then *order*.<br />
This means that the following uses are identical:
- `~resize webp 512kb lanczos 320x180`
- `~RESIZE Lanczos 320*180 WEBP .5mb`
- `~ReSize -r 320:180 -f webp --filesize 0.5MiB --lanczos`
- `~Resize --filesize="512kB" --mode='LANCZOS' --format="WebP" --resolution='320×180'`

The list of available data types and their functionality are below. Unless specified, arguments are *case-insensitive*:
- `string`: Any unicode text, case-sensitive, greedy (will take all other unmatched arguments in the command)
- `word`: Any unicode text, case-sensitive, non-greedy (can still include spaces if quoted)
- `url`: A URL, supplied as text or attachment; message links will be resolved if visible by the bot
- `image`: Any URL that resolves to an image, or a sticker/emoji
- `audio`: Any URL that resolves to an audio file
- `video`: Any URL that resolves to a video file
- `visual`: Any URL that resolves to an image or video file
- `media`: Any URL that resolves to an image, audio or video file
- `user`: A Discord user, supplied as @mention, user ID, username (must share at least one server with the bot) or display name (must share at least one server with both bot and requesting user).
  - (e.g. `@Miza`)
- `channel`: A Discord channel, supplied as #mention, channel ID, or channel name (must be in the current server)
- `role`: A Discord role, supplied as @&mention, role ID, or role name (must be in the current server)
- `guild`: A Discord server, supplied by ID or invite code
- `mentionable`: A Discord user, channel, role or server, supplied by ID or mention
- `message`: A Discord message, supplied by URL or ID (must be in the current channel)
  - (e.g. `https://discord.com/channels/123/456/789`)
- `emoji`: An emoji, supplied either as unicode, Discord representation, Discord emoji ID or Discord emoji URL
  - (e.g. `<a:emoji:123456>`, `https://cdn.discordapp.com/emojis/123456.webp`)
- `bool`: A [boolean value](https://en.wikipedia.org/wiki/Boolean_data_type), representing True or False, typically interpreted via the presence of `--keyword` or `--no-keyword`
- `ternary`: A [nullable](https://en.wikipedia.org/wiki/Nullable_type) boolean, representing True, False or None. Functions similarly to `bool` but has a third option for none/null values, typically used to distinguish a no-op from a disable operation.
- `enum`: An [enumerated value](https://en.wikipedia.org/wiki/Enumerated_type), representing one of a list of text choices, interpreted as `--keyword value` or simply `--value` if it does not conflict with any other keywords.
- `number`: Any number, represented by decimal notation or equation that may be evaluated by [SymPy](https://www.sympy.org/en/index.html)
  - (e.g. `1`, `-5.678e10`, `sin(pi/5)`, `sqrt(lim(diff(-atan(x)),x=-sqrt(-1.01)))`)
- `integer`: Any positive or negative natural number; floating points will be rounded
  - (e.g. `123`, `sqrt(1444)`)
- `resolution`: Two non-negative numbers separated by `:`, `x`, `*`, `×` or `,`; one or both may be omitted by specifying `-` instead, for commands that permit this
  - (e.g. `1920x1080`, `1:2`)
- `index`: An integer or [slice syntax](https://python-reference.readthedocs.io/en/latest/docs/brackets/slicing.html), in either Python (`:`) or Rust (`..`) syntax
  - (e.g. `0`, `12:34`)
- `colour`: A colour tuple of 3 or 4 numbers, supplied as either case-insensitive [name](https://en.wikipedia.org/wiki/List_of_colors_(compact)), hex code, or comma-separated values
  - (e.g. `red`, `#bf7fff`)
- `filesize`: A non-negative number followed by an optional scaling factor, representing the [binary unit for bytes of digital information](https://en.wikipedia.org/wiki/Binary_prefix)
  - (e.g. `1000`, `5KiB`, `1.6mb`).
- `timedelta`: A timestamp representing a duration of time. Uses the [dynamic-datetime](https://pypi.org/project/Dynamic-DateTime/) library for intelligent parsing in English, and may also accept Discord and Unix timestamps
  - (e.g. `3h40m`)
- `datetime`: A timestamp representing a date and optionally time of day. Timedelta inputs will be converted to a point before or after the current time. Also accepts Discord and Unix timestamps
  - (e.g. `2 hours before the last december 22nd, utc-12`)