# Prologue
### [Fire Red] How to add new Field Moves and make them work from the Party Menu, and How to add a reskinned clone of Rock Smash
Credits: 玉虫エリカ (Tamamushi Erika) and Defa for helping me understand how to modify the ASM 

***CREDIT IS REQUIRED!*** I spent nearly 2 and a half hours writing this tutorial (as you can see by the timestamps in this tutorial). (Ignore the fact the timestamps are all over the place; I wrote this tutorial out of order. It's been a long week.)
Theoretically speaking, this tutorial should work for HUBOL, but I am willing to bet that the offsets for these tables are not the same as they are in vanilla. If someone can find the offsets for these tables in HUBOL, or prove they are the same as they are in vanilla, I will update this tutorial with this newfound info and tell you how to do it in HUBOL as well, but for now, go into this, assuming it's vanilla only.

Defa gave me ASM code earlier that can add a field move that reads the Behaviour Byte of the tile in front of you instead of the NPC Sprite in front of you, which, I think, is really nifty for things like Secret Power or Whirlpool. I will likely be posting that here tomorrow, but for now, I don't want to think about tutorials.

I also know how to change which field moves are locked to which badge, I.E. make Strength locked to badge 7 instead of badge 4, or add a new badge lock; (FRLG normally only has 7 badge HMs despite there being 8 badges.) If someone asks me to, I can make a tutorial on this, too, but I'm not doing that until later.

Something I forgot to write in the tutorial but wish I did, so I'll put it here: The cursor callback table is the table of pointers that tells the game which ASM code to go to when performing a field move from the party menu, which is why we put the Rock Smash clone ASM pointer there. If you have your own ASM (for example, the behaviour byte code I mentioned above that I will share tomorrow), you would put that ASM's pointer at the end of the table.

# Instructions
To be added...