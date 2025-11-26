![Example Table](https://i.imgur.com/CDaVvIq.png)
# The Goal
This tutorial lets you add type-changing abilities to FireRed. Pokemon with these abilities change all moves of one type to another, similar to the later generation abilities **Pixilate, Normalize, Galvanize, and Refrigerate**. You can also provide power boosts, like how [Pixilate](https://bulbapedia.bulbagarden.net/wiki/Pixilate_(Ability)) gives a 20% boost to normal-turned-fairy moves.

Download the script: [Right click this text, choose `Save link as...`, and save it as an HMA file](https://raw.githubusercontent.com/haven1433/HexManiacAdvance/refs/heads/master/src/HexManiac.WPF/Scripts/Add%20Mechanics%20From%20Later%20Generations/AnyGame_PixilateStyleAbilities.hma).

# Using the Script
0. _(Optional)_ **If you haven't edited your move stats table format, you can skip this step.** Open this script in your favorite text editor and modify the line that mentions `BattleMove.type` if you've adjusted where your moves store their type. Likewise, you may want to change the part that mentions `BattleMove.power`. For example, if you've used HMA's move expansion routine, you'll want to change the type offset from `#2` to `#3`, and the power offset from `#1` to `#2`.
1. Open your FireRed romhack in HexManiacAdvance and then **drag-drop the script** over your rom. This will add the new table and the thumb code to use it.
2. Edit the new `data.abilities.typeswaps` table to change which types are modified by which abilities. By default, the script only puts one entry in the table, causing the Blaze ability to make all normal moves into Fire moves, scaling damage to 100% (no change). You can replace that one, it's only meant as an example.
3. **You can add multiple table entries for a single ability**. For example, you could make an ability `Normalize` that changes all types to Normal by adding one row for each type that you want the ability to change.
4. Add `Haven's Type-Swap Abilities` to your hack's Credits.

# Notes
* Moves that change their own types, like WeatherBall and Hidden Power, override this effect.
* Moves that don't care about types, like Sonic Boom and Dragon Rage, override this effect.
* Status moves like Thunder Wave are unaffected.