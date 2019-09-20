This page explains the various ways that a pokemon can learn and use moves in the game, and how to adjust those moves with HexManiacAdvance.

# Level Up Moves

## What are level up moves?
Most pokemon can learn moves by leveling up. For example, Bulbasaur learns Leech Seed at level 7.

## How are they stored in the ROM?
Each pokemon has a table of moves they can learn. Each moves takes up 2 bytes. 7 bits are used for the level, and 9 bits are used for the move. This means that pokemon can only learn 512 unique moves via leveling up. After the last move, the table ends with FF FF. Finally, the game maintains a table of pointers, where each pointer leads to one of these level-up move tables.

## How can I edit them with HexManiacAdvance?
You can edit the move directly by just typing in the value that you want with a level-move pair selected. For example, you can select a pair and then type `15 PoisonPowder` to make the pokemon learn PoisonPowder at level 15. Autocomplete can assist you when looking for moves.

You can also edit a pokemon's list of moves using the Text tool or Table tool. With either the pointer to the table selected or any entry in the table selected, open the Text tool or Table tool. Then you'll be able to freely edit and reorder the moves. This also lets you edit moves using copy paste. When using a tool, if you change the size of a table, HexManiacAdvance will automatically repoint the data for you to prevent collisions.

Note that when working with moves that have a space in the name, you'll have to put the move name in quotes.

