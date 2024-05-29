From this part on, it is assumed that you have your Parcelize module setup. If you do not, please read [this page!](https://github.com/arlowontprogram/Parcelize/wiki/Initialisation)

## Collecting Product Information
With Parcelize, you have the option to:
- Collect all hub products
- Collect the hub's bestselling product

To collect this information, respectively:
```lua
-- Built-in Parcelize types
-- Visualised here for your viewing experience ;)
type Packables = {
	Delivery: {string},
	DisplayRobux: boolean,
	IsUSDOnsale: boolean,
	USDPrice: number?,
	Stripe: {}
}

type Product = {
	Category: string,
	DecalId: number,
	Description: string,
	DeveloperProductId: number,
	Name: string,
	ProductId: ProductId,
	Stock: boolean | number,
	Tags: {string?},
	Packables: Packables?
}

-- [ ... ]
local ParcelInstance = ParcelAPI()

-- Fetches all the products on the desired hub, along with their product information
print(ParcelInstance:FetchProducts().HubId) --> "hAA2n..."

-- Fetches the current bestseller on the desired hub, along with the product information
print(ParcelInstance:FetchBestseller().Product.Name) --> "Super Cool Product Name"

```