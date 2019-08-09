Most trivial contributions are welcome. Fixing grammar, non-breaking changes, etc.

If you want to make a breaking change, e.g. renaming a DiscordServer property name, then you need to ask me on Discord. Easiest way to do so is to join my [server](https://greemdev.net/Discord) and ask.
If I say no, then the best idea is for you to not make that pull request, as the changes won't be accepted.
Chances are, that if I say no I'm already planning to make it myself or I don't want it in the bot.

## Do not make a Pull Request that completely nukes a dependency. 
I.e. do not make a PR that removes Qmmands entirely because Discord.Commands exists. Hint: there's a reason why I don't use Discord.Commands. Plus, Discord.Commands was removed as a dependency in `V3.x`.


## Contributing Commands:
- File name must be `<CommandName>Command`.
- File name must be, if multiple commands are in that file, `<CommandGroupName>Commands`.
  - Completely unrelated commands need to be in their own file.
- Make them partial classes of the Module they belong to.
- Command methods MUST have a name, relevant aliases, a Description, and a Usage remark even if it doesn't take any arguments.
- Command method must be `<CommandName>Async` and be a public async method returning [Task](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task?view=netcore-2.1).
  - If a command method doesn't do anything asynchronously, it may not be async. It needs to return a `Task.CompletedTask`, but still be a [Task](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task?view=netcore-2.1) if that is the case.
- If a command is in the Moderator or Admin/AdminUtility module, you must use the `RequireGuildModerator` or `RequireGuildAdmin` attribute (respectively).
  - If the bot is doing any admin actions you must also include the `RequireBotGuildPermission` or `RequireBotChannelPermission` attribute.
- If a command is in the BotOwner module, you must use the `RequireBotOwner` attribute. Do **NOT** use Discord.Net's `RequireOwner`, as that performs REST requests to get the *application owner* and not the owner defined in the config.

An example of a fully-compliant command can be found [here](https://github.com/GreemDev/Volte/blob/v2/src/Commands/Modules/Utility/BigEmojiCommand.cs).