# ParcelAPI Initialisation Guide

## Installation
To use the ParcelAPI module in your Roblox game, follow these steps:

1. Download the ParcelAPI module from the [GitHub repository](https://github.com/arlowontprogram/Parcelize).
2. Open Roblox Studio and navigate to the place where you want to use the module.
3. Insert a new Script into your game.

## Setup
Before initialising the ParcelAPI module, ensure you have obtained the necessary authentication token:

- **Secret Token**: Using [Roblox's Secret Store](https://devforum.roblox.com/t/secrets-store-general-availability/2892154), create a new secret with your token, set to allow requests to the following: `*.parcelroblox.com`. The module will automatically collect this token for you. _**Do not pass the first argument.**_
- **Manual Token**: **It is not recommened to leave secrets in plaintext**, however, *for testing purposes*, you may pass through your token as the first argument when calling the `ParcelAPI` module.

## Initialisation
Initialise a new ParcelInstance by following these steps:

1. Require the `ParcelAPI` module in your script
```lua
local ParcelAPI = require(<path>)
```

2. Define your authentication token (optional) and debugging preferences
```lua
local AuthToken = "eyJhbGciOiJIUzI1N..."
local ForceDebugging = true -- Set to true to enable debugging mode, if needed
```

3. Create a new `ParcelInstance` object
```lua
local ParcelInstance = ParcelAPI.new(AuthToken, ForceDebugging)
```

You're now ready to use the `ParcelInstance` to access ParcelAPI methods and data.

```lua
local ParcelAPI = require(<path>)
local AuthToken = "eyJhbGciOiJIUzI1N..."
local ForceDebugging = true

local ParcelInstance = ParcelAPI.new(AuthToken, ForceDebugging)
```