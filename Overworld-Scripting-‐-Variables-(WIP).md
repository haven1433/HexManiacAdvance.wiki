# Introduction 

This tutorial is centered around using variables in overworld (event) scripts via Hex Maniac Advance (HMA). 
In the context of a Gameboy Advance (GBA) game, variables are containers of numbers that always range from 0 (0x0) to 65,535 (0xFFFF). Some of them reside in the save file while others reside in RAM.
Certain commands require the usage of variables to keep track of data, and the Pokémon games for the GBA frequently use variables to keep track of the player's progress in their save file. 

Flags are also used for similar purposes, but they work differently and are not covered in this tutorial. In places that require a variable number, a flag number is not sufficient. 

# Resources 

The domain of valid variable numbers is rigid for the Generation 3 Pokémon games, so a ROM hacker cannot supply any number willy-nilly. Fortunately, the decompilations of Pokémon Ruby, FireRed, and Emerald have information on which variables are valid and unused. 

To access them in HMA, click [Help], then hover over [Online Reference Content] and the name of the ROM that's being edited, and select [List of Script Variables]. You'll be redirected to a GitHub page that lists each variable in the game: the name & the number. The variables in Pokémon Ruby are the same as in Pokémon Sapphire; likewise, the variables in Pokémon FireRed are the same as in LeafGreen.

![Animated GIF of finding the variables page from HMA](https://github.com/haven1433/HexManiacAdvance/assets/80070404/f7331a90-91d1-43e3-9cd7-f5497dffb03d)

# Commands that use Variables

Quite a few commands use variables as parameters and/or modify the values of some variables after being executed. Some common ones will be listed below: