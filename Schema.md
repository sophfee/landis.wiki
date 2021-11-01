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