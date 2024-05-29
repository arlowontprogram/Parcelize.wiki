From this part on, it is assumed that you have your Parcelize module setup. If you do not, please read [this page!](https://github.com/arlowontprogram/Parcelize/wiki/Initialisation)

## Collecting Player Information
Given a UserId, you can collect this information:
- DiscordId,
- DiscordTag,
- IsVerified (with Parcel),
- RobloxId

As well as:
- User Owned Products

To collect this information, respectively:
```lua
-- [ ... ]
local ParcelInstance = ParcelAPI()

local UserId = 110029109

-- Fetches the player's profile, whether or not they are verified, and their DiscordId, if they have verified with Parcel
print(ParcelInstance:FetchPlayerProfile(UserId , "roblox"))
--> { DiscordId = 1299283699927323218, IsVerified: true, RobloxId: 110029109, DiscordTag: "supercool_" }

-- Fetches two variations of the desired hub's descriptions, both a Long and a Short variation
local OwnedProducts = ParcelInstance:FetchPlayerOwnedProducts(UserId)

for _, Product in pairs(OwnedProducts) do
	print(Product.Name) --> Luxury BMW M Series.. or, something.
end

```