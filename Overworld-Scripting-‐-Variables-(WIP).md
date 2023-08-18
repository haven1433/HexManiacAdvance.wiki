# Introduction 

This tutorial is centered around using variables in overworld (event) scripts via Hex Maniac Advance (HMA). 
In the context of a Gameboy Advance (GBA) game, variables are containers of numbers that always range from 0 (0x0) to 65,535 (0xFFFF). Some of them reside in the save file while others reside in RAM.
Certain commands require the usage of variables to keep track of data, and the Pokémon games for the GBA frequently use variables to keep track of the player's progress in their save file. 

Flags are also used for similar purposes, but they work differently  and are not covered in this tutorial. In places that require a variable number, a flag number is not sufficient. 

# Resources 

The domain of valid variable numbers is rigid for the Generation 3 Pokémon games, so a ROM hacker cannot supply any number willy-nilly. Fortunately, the decompilations of Pokémon Ruby, FireRed, and Emerald have information on which variables are valid and unused. 

To access them in HMA, click [Help], then hover over [Online Reference Content] and the name of the ROM that's being edited, and select [List of Script Variables]. You'll be redirected to a GitHub page that lists each variable in the game: the name & the number. 

<iframe src="https://i.imgur.com/takddlm.mp4" title="Animated GIF of finding the variables page from HMA"></iframe>
![Animated GIF of finding the variables page from HMA](https://i.imgur.com/takddlm.mp4)
![Image of Emerald's variables]()