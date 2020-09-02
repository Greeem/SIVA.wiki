What can the bot do? This stuff!

As of Volte V4, we will be using DSharpPlus. This should make the bot more stable!


**Features**:
- **NEW**: Starboard
  - Show of your Discord's best messages.
  - Intuitive logic to prevent duplicates, users starring messages more than once, and other exploits.
- **NEW**: Interactivity
  - Commands that show lists of something, for example the module help command, it will now be paginated. This means you can click on reactions on the embedded message to switch pages.
  - The Poll command can now be put on a timer and is done via DSharpPlus's Interactivity Extension.
    - DISCLAIMER: Currently, you *need* to provide a timer, but when V4 is released that will not be the case.
- **NEW**: Command Groups
  - Commands that were once prefixed with the same word, i.e. "TagCreate" and "TagStats" are now in supgroups; in TagCreate's case, the `Tag` group.
    - This means that grouped commands now need a space in order to invoke them. Example: `Tag Create Hi Hello!`
  - A full list of commands and their new groups will be in the V4 release notes. For reference, in the Admin module there's submodules as well, such as Starboard Module. That means that StarboardModule can only be used by guild admins.
- **NEW**: For Developers
  - Not much in Volte's overall structure has changed; but there are some tweaks that will me made readable on release day.
  - Volte's logger is now using Microsoft.Extensions.Logging. This means that the logger, while the public methods haven't changed, means you can use it as a Microsoft logger for ASP.NET (for example).
- Autorole       
  - Give people roles right when they join your Discord guild.
- Welcome        
  - Welcome new people when they join your guild. Completely customizable!
- Antilink       
  - Prevent people from advertising their Discord guilds in yours.
- Mass Mention Checks
  - Delete messages containing @everyone, @here, or more than (individual user) 10 mentions.
- Moderation     
  - Ban, Kick, Softban, and more! Manage your members.
- Blacklist      
  - Blacklist certain words/phrases from being said in your server.
    - *This does not factor in 1337sp33k, so "shit" can get deleted and "sh1t" can't.*
- SelfRole       
  - Create a list of roles that members can give themselves at will.
- Tags
  - Create tags to show users pre-set information, set by yourself!
- Utility        
  - Create polls, show someone's avatar, submit feedback for Volte, BigEmoji, Quote command, and more.
- Modlog
  - Log moderation actions performed by your moderators done through Volte.
- Owner Commands
  - The user with the ID set as Owner in the configuration has access to the extremely powerful commands, like SetAvatar and Shutdown, and also Eval. 
    - Eval lets you do just about anything with C# very quickly-- if you can code it, and it's probably one of the best ones out there for C# bots (Idk, I don't search for C# eval commands too often)