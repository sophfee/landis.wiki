# What are chat commands?
Very simple, whenever you press "/" you see a bunch of messages show up that display different commands and what they do. It uses a very simple system to do this. They always run on the server to ensure the player is supposed to run this command, you can use NET messages to send information back to the client.

# Fields
* `Boolean` RequiresAlive - Does the command runner need to be alive to use this command?
* `Boolean` RequiresArgs - Does the command require arguments to run (ex: /example argument1 argument2)
* `Enum` PermissionLevel - What permission does the runner need to use this command.
* `String` HelpDescription - The text displayed whenever you see the command when you press "/"
* `Function` onRun ( self, ply, args ) - self is the table of the command, ply is the runner, args is the arguments. This is called whenever you run the command.

# How do I make a chat command
Look at the "luarunner" command for example
```lua
local luaRunnerCommand = {
	RequireAlive    = false,
	RequireArgs     = false,
	PermissionLevel = PERMISSION_LEVEL_SUPERADMIN,
	HelpDescription = "Open the Lua Runner.",
	onRun  = function(self,ply,args)
		if ply:IsSuperAdmin() then -- This is technically unneccessary.
			ply:ConCommand("luarunner") -- Run the luarunner command on the client sent from the server
		end
	end
}
landis.chat.RegisterCommand("/luarunner",luaRunnerCommand) -- Register the command with the name "/luarunner"
```