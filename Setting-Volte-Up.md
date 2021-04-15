New to Discord bots? Just generally confused on how Volte works? 
You've come to the right place!

Volte messages you basic instructions when you add it to your server (it messages the owner, not the person that invited it).

Admin Role is required to be setup for anyone but the server owner to use admin commands. It locks those commands to the owner only, until that role is set.
Mod Role is the same, but for moderation commands. Only the server owner can kick/ban/etc until that is configured (or admins, if admins have been configured by mods haven't). 
Once it's configured, anyone with the proper roles can use their level of commands. If someone has the Admin role, but not the Moderator role, they'll be able to use the Admin commands as well as the Moderator commands since Admin is a "higher position" of power. Server owner has access to every module (except the BotOwner module, as that contains dangerous:tm: stuff, such as Eval, Shutdown, etc.)

You can also set Admin and Mod roles to the same role if you only have one and not the other.

The Bot Owner on any given instance of Volte bypasses all-server level permissions. This *will not* ***ever*** be abused on public Volte, but this bot *is* open-source so I can't speak for instances not operated by myself (GreemDev).
Permission bypass used to not exist, but I implemented it as some owners were having trouble with setting up the bot on their server so the bot owner can set it up for them if they want to.