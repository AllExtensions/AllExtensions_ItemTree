# AllExtensions: ItemTree

The ItemTree module for [AllExtensions](https://github.com/AllExtensions/AllExtensions).
For World of Warcraft: Forever (interface 16001).

Hover a recipe card in ItemTree's Professions tab to see what the made item sells for on
the auction house and to a vendor, and the profit per craft and for the crafts needed to
reach the target level. The module needs AllExtensions and ItemTree.

## Folders

`AllExtensions_ItemTree` is the module's addon folder.

## Installing

The AllExtensions download includes this folder. To install from this repository, copy
`AllExtensions_ItemTree` into `Interface\AddOns`, next to `AllExtensions`. Restart the game.

## Working on it

Clone AllExtensions and this module into the same parent folder.

    git clone https://github.com/AllExtensions/AllExtensions
    git clone https://github.com/AllExtensions/AllExtensions_ItemTree

The offline tests, build script, and install script are in `AllExtensions`. They read this
module from `AllExtensions_ItemTree` next to it.

See the [module author guide](https://github.com/AllExtensions/AllExtensions/blob/HEAD/docs/MODULES.md)
for the module API and how to fork a module.

## License

MIT. See [LICENSE](LICENSE).
