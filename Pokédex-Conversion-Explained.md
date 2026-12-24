# Pokédex Order Tables

The generation 3 pokémon games have 2 separate pokédex lists: one for each pokémon's 'regional dex' order, and the other for each pokémon's 'national dex' order. These terms are quoted because that's how they work for Ruby, Sapphire, and Emerald, but not for FireRed and LeafGreen. See below for more details on FireRed / LeafGreen.

Since each pokémon has 2 different dex locations, GameFreak decided to include a 'conversion' table, that lets them jump straight from a pokémon's regional number to their national number. Here are some examples:
```
@data.pokedex.regional/treecko 1
@data.pokedex.national/treecko 252
@data.pokedex.hoennToNational/0 252
```
```
@data.pokedex.regional/bulbasaur 203
@data.pokedex.national/bulbasaur 1
@data.pokedex.hoennToNational/202 1
```
Note that the third table (`data.pokedex.hoennToNational`) can be determined using the values in the other two tables. Specifically, the third table's result at the index given by `data.pokedex.regional` is the value given by `data.pokedex.national`. Note that the indexes are off by one, because the pokédex starts indexing at `1` while HexManiacAdvance starts indexing at `0`.

# Automatic Update

Because the third table can be determined automatically, HexManiacAdvance can calculate the appropriate values for the conversion tables. It will give you the option to do this any time that:
* The conversion tables values are currently incorrect. This is usually because you changed one or both pokédex orders.
* Each pokémon in each dex has consistent numbering. That is, if two pokémon have the same regional number, then they also have the same national number.

To make HexManiacAdvance calculate the values of the third table for you, select `Utilities -> Pokédex -> Update Dex Conversion Table`.

# FireRed and LeafGreen

In FireRed and LeafGreen, you'll notice that the `data.pokedex.regional` table still looks exactly like the Hoenn regional dex, not like the Kanto regional dex. That's because GameFreak decided to cheat a little: in these two games, the regional dex and national dex use the same table (`data.pokedex.national`), and the other two tables mentioned here are ignored. They simply place a limiter in the `data.pokedex.national` data to limit it to 151 pokémon, which isn't too difficult, since a similar limiter already was in use for the hoenn dex. (Note that in Ruby/Sapphire/Emerald, every pokémon gets a regional-dex number, even if it's not in the regional dex.) You can edit the length of the regional dex using `scripts.pokedex.regional.length`.

Anyway, that means that keeping the `data.pokedex.hoennToNational` table in sync doesn't really matter for FireRed / LeafGreen. However, the functionality is still available, in case you choose to modify FireRed / LeafGreen to take advantage of these extra tables.
