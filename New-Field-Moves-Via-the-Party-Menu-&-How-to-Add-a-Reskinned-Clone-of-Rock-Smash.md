# Prologue
### [Fire Red] How to add new Field Moves and make them work from the Party Menu, and How to add a reskinned clone of Rock Smash
Credits: 玉虫エリカ (Tamamushi Erika) and Defa for helping me understand how to modify the ASM 

***CREDIT IS REQUIRED!*** I spent nearly 2 and a half hours writing this tutorial (as you can see by the timestamps in this tutorial). (Ignore the fact the timestamps are all over the place; I wrote this tutorial out of order. It's been a long week.)
Theoretically speaking, this tutorial should work for HUBOL, but I am willing to bet that the offsets for these tables are not the same as they are in vanilla. If someone can find the offsets for these tables in HUBOL, or prove they are the same as they are in vanilla, I will update this tutorial with this newfound info and tell you how to do it in HUBOL as well, but for now, go into this, assuming it's vanilla only.

Defa gave me ASM code earlier that can add a field move that reads the Behaviour Byte of the tile in front of you instead of the NPC Sprite in front of you, which, I think, is really nifty for things like Secret Power or Whirlpool. I will likely be posting that here tomorrow, but for now, I don't want to think about tutorials.

I also know how to change which field moves are locked to which badge, I.E. make Strength locked to badge 7 instead of badge 4, or add a new badge lock; (FRLG normally only has 7 badge HMs despite there being 8 badges.) If someone asks me to, I can make a tutorial on this, too, but I'm not doing that until later.

Something I forgot to write in the tutorial but wish I did, so I'll put it here: The cursor callback table is the table of pointers that tells the game which ASM code to go to when performing a field move from the party menu, which is why we put the Rock Smash clone ASM pointer there. If you have your own ASM (for example, the behaviour byte code I mentioned above that I will share tomorrow), you would put that ASM's pointer at the end of the table.

# Instructions
First, we want to go to 45A788, and CUT AND PASTE these bytes somewhere to free space. Write down and remember the offset we pasted it to. From this point on, I'm going to refer to this later as the **"cursor callback table."**

(figure 1)

Next, we want to go to 45A76E. This is the **field move table.** Notice the numbers 94, 0F, 13, 46, 39, F9, 7F, 64, 5B, D0, 87, and E6. These are the index numbers (in hex) of the field moves in order: Flash, Cut, Fly, Strength, Surf, Rock Smash, Waterfall, Teleport, Dig, Milk Drink, Soft-Boiled, and Sweet Scent. At the very end, there is an 0C byte. This 0C tells us that this is where the table ends. We want to add our new move. For this example, I'm going to use Brick Break and teach you how to make a Rock Smash clone.

(figure 2)

The index number for Brick Break is 280, which, when translated to hex, is 0x118. In little endian, we're going to add 18 01 to the table by deleting 0C 00, adding 18 01, and then adding 0C 00 to the end of the table like this:

(figure 3)

Now, go to 45A618. There is a table highlighted here that contains all of the options that can be shown on the party menu when you select a Pokémon. CUT AND PASTE this somewhere to free space.

(figure 4)

Now that we've repointed this table somewhere else, in the table viewer, click the bottom entry on the table, and click [Add 1 New].

(figure 5)

A new copy of Sweet Scent has appeared at the end of the name table; double-click the link, and it will take you to the move names table.

(figure 6)

Find the move you want to add as a field move, and copy its address.

(figure 7)

Go back to the table we were just looking at, and paste the address we just copied to the newest entry on the table.

(figure 8)