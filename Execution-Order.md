# Execution Order
With Landis, each category of files is labelled by execution order.

Lib - This loads required files, this is only loaded by the Framework. Current libraries are tween, outline, and vgui 3d2d.

Core - These files are only loaded from the Framework itself, it doesn't look for files in a schema in the core directory (gamemode/core) Core inherits GM and can use the functions provided.

Plugins - These files are loaded on the Framework first, then the Framework loads the schema main directory, then loads the Schema's plugins. **Plugins are always loaded last, so if your code depends on something else, put it in plugins.**

Schema - Loaded after the entirety of the framework has loaded, here you initialize your Teams, Items, Vendors, etc.

Schema Plugins - Plugins from your Schema are loaded last, these are things that depend on everything else