# What are Vendors?
Vendors are simply NPCs that execute code when you use (E) on them, though, landis includes it's own subclasses, such as Merchants.

# Fields
* `String` UniqueID - A unique identifier for the Vendor.
* `String` Behavior - The way a Vendor performs.
* `String` DisplayName - What appears when you hover over a Vendor.
* `String` Description - Text displayed under the DisplayName.
* `String` Panel - The VGUI Component used by the Vendor.
* `Table` Model - The details for the model used.

# Model Fields
These are all the fields under the "Model" table.
* `String` Path - The path to the model you want to use.
* `Integer` Skin - The index of the skin of the model you want to use.
* `Table` Bodygroup - Specify the Bodygroups by using the table index and value to set a Bodygroup for the Vendor.

# How do I make one?
```lua
local VENDOR = landis.lib.CreateVendorTable() -- This is needed so you have all the default properties

VENDOR.UniqueID    = "example_vendor"
VENDOR.Behavior    = "basic" -- This opens a panel specified when used.
-- The name that appears at the top when hovering over the entity
VENDOR.DisplayName = "Example Vendor"

-- The white text that shows under the top text
VENDOR.Description = "This is an example for the Vendor system."

-- The model that you want to use's path
VENDOR.Model.Path  = "models/player/impulse_zelpa/male_09.mdl"

-- The Selected skin for the model
VENDOR.Model.Skin  = 6

-- Table for each bodygroup you want to use.
VENDOR.Model.Bodygroup[1] = 12 -- Bodygroup ID, Value
VENDOR.Model.Bodygroup[2] = 5
VENDOR.Model.Bodygroup[3] = 2
VENDOR.Model.Bodygroup[4] = 1
VENDOR.Model.Bodygroup[5] = 1

VENDOR.Panel = "VendorPanel" -- The VGUI Component you want to open when using the vendor.

landis.lib.RegisterVendor( VENDOR )
```
This created a basic Vendor that just opens a blank `DFrame` whenever you press E. All Panels opened by the Vendor system should inherit VendorPanel, otherwise, the vendor system could break.

# Merchants
Merchants are still being developed, however, when finished: they will be NPCs that can buy and sell items by using a very simple table. This section will be updated as this system is being created.