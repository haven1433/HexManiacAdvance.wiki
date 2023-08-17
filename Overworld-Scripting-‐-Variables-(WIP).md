# Introduction 

This tutorial is centered around using variables in overworld (event) scripts. 
In the context of a Gameboy Advance (GBA) game, variables are containers of numbers that always range from 0 (0x0) to 65,535 (0xFFFF). Some of them reside in the save file while others reside in RAM.
Certain commands require the usage of variables to keep track of data, and the Pokémon games for the GBA frequently use variables to keep track of the player's progress in their save file. 

Flags are also used for similar purposes, but they work differently  and are not covered in this tutorial. In places that require a variable number, a flag number is not sufficient. 