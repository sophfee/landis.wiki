# What is a Schema?
A schema is a gamemode created using the Landis framework. A schema is used to create things like Items, Teams, and NPCs for your specific gamemode!

# Hooks

## `SCHEMA:ShouldDrawElement( string element )`

### Parameters
`string` **element** - The element that we are checking to draw.

### Returns
`boolean` **shouldDraw** - Do you want to draw this HUD element?

### Description
This hook is used to determine what custom HUD elements we should draw. Defaults are: `Crosshair`, `Health`, `Armor`, and `Ammo`

## `SCHEMA:ShowRankInChat( Player ply, string rank )`

### Parameters
`Player` **ply** - The player we are checking.  
`string` **rank** - The UserGroup of the player.

### Returns
`boolean` **show** - Do you want to show this rank in chat?

### Description
This hook is used to determine who's rank should appear in the chat, by default it shows all ranks in the chat.