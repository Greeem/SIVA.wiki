A command argument wrapped in {} means that it is required. If it is wrapped in [], then it is optional and can be omitted.

**This is a list of common command arguments used inside of Volte's commands. Use this to understand exactly what you need to provide the bot!**

- [String](https://docs.microsoft.com/en-us/dotnet/api/system.string?view=netcore-3.1)
  - A series of characters, usually enclosed in quotation marks ""; though this is typically not required for Volte commands.
- [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean?view=netcore-3.1)
  - A true or false value. Can be provided as many other words, such as yes, enable, or even yeah for true; and no, disable, or nah for false. (There's more words available but this is just an example)
- [Int](https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=netcore-3.1)
  - A 32-bit Integer. Just a standard number. Cannot be higher than `2147483647`, as that is the limit for 32-bit integers.
- [RestUser](https://docs.stillu.cc/api/Discord.Rest.RestUser.html)
  - A Discord User obtained from REST (because they may not be in the Guild anymore). Can be provided via ID only, unless they're still in your client's cache, in which case you can mention them. If you're unsure, just stick to using an ID.
- [Member](https://docs.stillu.cc/api/Discord.WebSocket.SocketGuildUser.html)
  - A Discord User in a Guild context (aka Server Member). Can be provided via mention, user ID, username, nickname or username#tag.
- [Role](https://docs.stillu.cc/api/Discord.WebSocket.SocketRole.html)
  - A Discord Role. Can be provided via ID or name.
- [Channel](https://docs.stillu.cc/api/Discord.WebSocket.SocketTextChannel.html)
  - A Discord Text Channel. Can be provided via ID or name.
- [Color](https://docs.stillu.cc/api/Discord.Color.html)
  - A Discord Color. Can be provided via #hex code or an RGB value (separated by a single space).
- [Tag](https://github.com/Ultz/Volte/blob/v3/src/Commands/TypeParsers/TagParser.cs)
  - A Volte Tag. Can only be provided via name.
- [Emote](https://docs.stillu.cc/api/Discord.IEmote.html)
  - A Discord Emote or unicode emoji. Can be provided via using said emoji/emote.
- [Guild](https://docs.stillu.cc/api/Discord.WebSocket.SocketGuild.html)
  - A Discord Guild (Server). Typically used only in **BotOwner** commands. Can be provided via ID or name.
- [Ulong](https://docs.microsoft.com/en-us/dotnet/api/system.uint64?view=netcore-3.1)
  - A Discord Entity's ID. A 64-bit unsigned integer. [Can be obtained by enabling Developer Mode on Discord.](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-)
