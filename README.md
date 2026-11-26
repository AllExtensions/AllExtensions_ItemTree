# AllExtensions: ItemTree

Hover over a recipe card in ItemTree's Professions tab to see what the item sells for and how much you gain or lose by crafting it. This module for World of Warcraft: Forever (interface 16001) needs ItemTree and [AllExtensions](https://github.com/AllExtensions/AllExtensions).

- The tooltip shows the sale price of one item on the auction house and to a vendor. For the auction house, it uses the cheapest listing. If that price is missing, it checks ItemTree's auction price. For a vendor, it uses the item's vendor sell price.
- **Auction house cut** sets the percentage the auction house keeps. Use 5 at your faction's auction house and 15 at a neutral auction house. The default is 5. The tooltip shows the auction house price minus the cut. The deposit is not counted.
- Profit per craft is the sale value of everything one craft makes, minus the cost of that craft's materials. If ItemTree gives no craft count or materials list, the tooltip shows only the sale prices.
- Profit to reach the target level uses ItemTree's total cost, including a pattern or trainer fee when ItemTree counts one. If ItemTree gives no target level, the tooltip shows profit for the listed number of crafts.
- With material prices and only one known sale price, the tooltip shows profit for that sale. If a listed material has no price, or the crafted item has neither sale price, the tooltip says the profit is unknown. It names the item when ItemTree provides a name.

**Enable module** is the only switch. The module adds the tooltip lines without editing ItemTree's files.

<details>
<summary>Commands</summary>

| Command | What it does |
| --- | --- |
| `/ae itemtree` | Opens the ItemTree module. |

</details>

## Installing

The ItemTree module's download includes only its addon folder. Install the AllExtensions core separately. To install from this repository, copy `AllExtensions_ItemTree` into `Interface\AddOns`, next to `AllExtensions`. Restart the game.

## Working on it

Clone AllExtensions and this module into the same parent folder.

    git clone https://github.com/AllExtensions/AllExtensions
    git clone https://github.com/AllExtensions/AllExtensions_ItemTree

The offline tests, build script, and install script are in `AllExtensions`. They read this module from `AllExtensions_ItemTree` next to it.

For the module API and how to fork a module, see the [module author guide](https://github.com/AllExtensions/AllExtensions/blob/HEAD/docs/MODULES.md).

## License

MIT. See [LICENSE](LICENSE).
