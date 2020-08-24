A command argument wrapped in {} means that it is required. If it is wrapped in [], then it is optional and can be omitted.

**This is a list of common command arguments used inside of Volte's commands. Use this to understand exactly what you need to provide the bot!**

- [String](https://docs.microsoft.com/en-us/dotnet/api/system.string?view=netcore-3.1)
  - A series of characters, usually enclosed in quotation marks ""; though this is usually not required for Volte commands.
- [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean?view=netcore-3.1)
  - A true or false value. Can be provided as many other words, 
such as yes, enable, or even yeah for true; and no, disable, or even nah for false.
- [Int](https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=netcore-3.1)
  - A 32-bit Integer. Just a standard number.
- [Member](https://dsharpplus.github.io/api/DSharpPlus.Entities.DiscordMember.html)
  - A Discord User in a Guild context (aka Server Member). Can be provided via mention, user ID, username, nickname or username#tag.
- [Role](https://dsharpplus.github.io/api/DSharpPlus.Entities.DiscordRole.html)
  - A Discord Role. Can be provided via ID or name.
- [Channel](https://dsharpplus.github.io/api/DSharpPlus.Entities.DiscordChannel.html)
  - A Discord Text Channel. Can be provided via ID or name.
- [Color](https://dsharpplus.github.io/api/DSharpPlus.Entities.DiscordColor.html)
  - A Discord Color. Can be provided via #hex code or an RGB value (separated by a single space).
- [Tag](https://github.com/Ultz/Volte/blob/v3/src/Commands/TypeParsers/TagParser.cs)
  - A Volte Tag. Can only be provided via name.
- [Emote](https://dsharpplus.github.io/api/DSharpPlus.Entities.DiscordEmoji.html)
  - A Discord Emote or unicode emoji. Can be provided via using said emoji/emote.
- [Guild](https://dsharpplus.github.io/api/DSharpPlus.Entities.DiscordGuild.html)
  - A Discord Guild (aka "Server"). Typically used only in Owner commands. Can be provided via ID or name.
- [Ulong](https://docs.microsoft.com/en-us/dotnet/api/system.uint64?view=netcore-3.1)
  - A Discord Entity's ID. A 64-bit unsigned integer. [Can be obtained by enabling Developer Mode on Discord.](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-)
