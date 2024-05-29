# Collecting Hub Information with Parcelize

From this part on, it is assumed that you have your Parcelize module setup. If you do not, please read [this page!](https://github.com/arlowontprogram/Parcelize/wiki/Initialisation)

## Collecting Hub Information
You can collect three different "details" about the specified hub:
- Description,
- Information `(Total sales, MusicId)`,
- Terms

To collect this information, respectively:
```lua
-- [ ... ]
local ParcelInstance = ParcelAPI()

-- Fetches the Hub's current information, such as total sales and music playing
print(ParcelInstance:FetchHubInfo()) --> { TotalSales: 129, MusicId: 1848354536 }

-- Fetches two variations of the desired hub's descriptions, both a Long and a Short variation
print(ParcelInstance:FetchHubDescription()) --> { LongDescription = "Long hub description! Very lengthy.", ShortDescription = "Short, brief summary." }

-- Fetches the Hub's current terms and conditions, if they have any
print(ParcelInstance:FetchHubTerms()) --> { Terms = "Boring legal stuff..." }

```