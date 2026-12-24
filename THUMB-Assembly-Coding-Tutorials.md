Most of the game's core functionality is handled in THUMB code, a type of assembly code that the Game Boy Advance can understand. The instructions are very simple, and they occur very, very quickly. Even small tasks, like opening up the start menu, require a myriad of lines of code. It is one of the most advanced things for a ROM hacker to tackle, so the guides are here to help them get started on editing such core functionality.

# Warning!
Be _very careful_ when editing THUMB code! Since there is no error checking, even a small typo in the code can cause the game to crash or other unexpected behaviors that may be hard to spot, let alone track down. If you are following a guide, double-check the code you are inserting, and _always_ make backups of your ROM! 

# Inserting THUMB Code

Author: Starstruck Shiny
* Part 1: https://youtu.be/gbihXV8i13w
* Part 2: https://youtu.be/Tv0AhiQAlws

Most features ROM hackers want in their projects have already been provided by someone else on places like https://pokecommunity.com. These video tutorials go over importing those code segments into different ROM hacks. There is a pattern that is easy to acquire: Put the THUMB code into free space, and go somewhere else in the ROM to change a couple of bytes. Note that some things are limited to FireRed or Emerald, so it is important to ensure that the code being inserted corresponds to the right ROM engine lest bugs and crashes incur.

The examples covered in the tutorial include adding the No Guard ability, attempting to import the Generation VI Destiny Knot breeding mechanics, and implementing the trainers with EVs utility to allow trainers to have custom EV spreads, IV spreads, and natures on their Pokémon.

# A Guide to Assembly

Author: Defa
* View here: https://adriccustoms.com/guides/defa/assembly-guide

# Editing THUMB Code

Author: modder00
* Download here: [Thumb tutorial with HMA.pdf](https://github.com/user-attachments/files/36785656/Thumb.tutorial.with.HMA.pdf)
