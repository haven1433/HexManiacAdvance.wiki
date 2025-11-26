# Table of Contents
TBA

## What is the difference between ROM hacking and Pokémon Essentials?
Pokémon Essentials is a utility for making Pokémon fan games via a platform called RPG Maker. It helps with making a Pokémon game using some existing assets without starting completely from scratch. Meanwhile, ROM hacking involves using Hex Maniac Advance to edit an existing ROM (`.gba` file) where all of the original 386 Pokémon, 354 moves, etc. are present. Games edited this way are ROM hacks, which are also Pokémon fan games.

## What is HUBOL?
HUBOL is short for "Haven's Unofficial Build of Leon's DPE/CFRU Rombase." It's a utility that adds modern-gen mechanics (like Z-moves), Pokémon, moves, and more. With it, you can make your ROM hacks as robust as Pokémon Radical Red and have them configurable in Hex Maniac Advance! **Important: Make a copy of your regular FireRed ROM first!** To apply it to the _copy_ of your clean ROM, go to [Utilities], [Misc], and click [Apply HUBOL DPE CFRU]. 

[This page](https://github.com/haven1433/HexManiacAdvance/wiki/Haven's-Unofficial-Build-Of-Leon's-Dynamic-Pokemon-Expansion---Complete-FireRed-Upgrade-Rombase) has some more information. Note that this is only available for **FireRed v1.0** and not other base ROMs.

## Can I get Generation 9 Pokémon?
Not really. The HUBOL only adds Pokémon from generations 4 to 8, and there hasn't been a ROM base compatible with Hex Maniac Advance that contains the Paldea roster. You will have to manually replace existing Pokémon to fit in the generation 9 Pokémon.

## Can I edit the "?" slots between Celebi and Treecko?
<img src="https://i.imgur.com/yZPPnh6.png" width=700>

There are a handful of empty spaces in between. **You _can_ edit them, but there are caveats.** Note that all 25 spaces share the same palettes, sprites, and cries. These slots are hard-coded to use Unown's cry. Also, there are no Pokédex entries for these slots, so catching them in Pokémon Emerald will cause crashes. Some of these problems can be worked around, however.

### Solutions
In the Pokémon table, click on one of the "?" slots. For the three times that you see "This is used by 25 pointers.", you will need to click [Repoint] and [All] so that HMA makes the necessary copies. You will then be able to edit the sprites freely.

You can use the `givePokemon` command to give players one of the "?" slots to bypass the Pokédex.
