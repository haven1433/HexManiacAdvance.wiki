![Example Table](https://i.imgur.com/FjJRcs2.png)
# The Goal
This tutorial lets you add pixilate-style abilities to FireRed. You'll be able to make abilities that change moves of one type to another, or even many types to other types, similar to the later generation abilities Pixilate, Normalize, Galvanize, and Refrigerate. Note that this does _not_ provide the 20% power boost to effected moves, but can make a move become STAB.

Download the script: [Right click this text and choose `Save link as...`](TODO).

# Using the Script
0. (Optional) Open this script in your favorite text editor and modify the line that mentions `BattleMove.type` if you've adjusted where your moves store their type. For example, if you've used HMA's move expansion routine, you'll want to change the `#2` on this line to `#3`. If you haven't edited your move stats table format, you can skip this step.
1. Open your FireRed romhack in HexManiacAdvance and then **drag-drop the script** over your rom. This will add the new table and the thumb code to use it.
2. Edit the table to change which types are modified by which abilities. By default, the script only puts one entry in the table, causing the Blaze ability to make all normal moves into Fire moves. You can delete that one, it's only meant as an example.
3. **You can add multiple rows for a single ability**. For example, you could make an ability `Normalize` that changes all types to Normal by adding one row for each type that you want the ability to change.
4. Add `Haven's Type-Swap Abilities` to your hack's Credits.

# Notes
* Moves that change their own types, like WeatherBall and Hidden Power, override this effect.
* Moves that don't care about types, like Sonic Boom and Dragon Rage, override this effect.
* Status moves like Thunder Wave are unaffected.