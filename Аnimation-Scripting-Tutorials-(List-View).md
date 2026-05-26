These tutorials are centered around creating and editing move animations for the Generation III handheld games. All move animations use their own scripting language (denoted by the `asc` formatting in Hex Maniac Advance) to configure their appearance during battles. It aims to teach ROM hackers the basics and intricacies of animation scripting and using the different elements of move animations to make new moves stand out from the existing ones. The ordering of these tutorials can change at any time.

[PC-Friendly Version](https://github.com/haven1433/HexManiacAdvance/wiki/%D0%90nimation-Scripting-Tutorials)

## Expanding Move Particles [(video)](https://youtu.be/2wQnJMhmnaQ)

Some moves from later generations might not necessarily use the existing graphics, so adding more of them to the game is an option to make their animations stand out. However, moving this table to another location would cause a few problems, such as messing up Groudon's rocks in the introduction scene and the sparkle animation when sending out a shiny Pokémon. This tutorial demonstrates solving those problems. 

## Recoloring Move Particles [(video)](https://www.youtube.com/watch?v=KnYBjgV8A_o)

This tutorial demonstrates making a few later-generation move animations that are based off of existing animations, but with recolored graphics. Expanding the table of move particles is recommended to avoid jeopardizing vanilla moves' animations. Not all move animations can be used with different particle colors because of limitations with the `createvisualtask` command (as opposed to the lax `createsprite` command).

## Mixing & Matching Move Particles [(video)](https://www.youtube.com/watch?v=KjoV5cVBCpE)

This tutorial also demonstrates making a few move animations from later generations that are based off of existing animations; however, we will switch out entire move particles instead of just color palettes. Different move particles have different sizes and number of animation frames (distinct sprites in the same "slot"), so there are changes you will need to make in the sprite template data (referenced by a `createsprite` command) so that the animation does not play out weirdly. 

## Move Animation Backgrounds [(video)](https://www.youtube.com/watch?v=JgPkCWtd6x8)

Some move animations change the generic battle background to a special background (such as an icy background, an impact background, or a high-speed background) to add more emphasis to the moving pictures on the screen. This tutorial demonstrates creating more of those special backgrounds, using them in move animations, understanding single-color backgrounds, and applying special effects to the backgrounds, making them move.