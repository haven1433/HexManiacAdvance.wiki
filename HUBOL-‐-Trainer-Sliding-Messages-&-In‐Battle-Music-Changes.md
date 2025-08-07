Click [here](https://github.com/haven1433/HexManiacAdvance/wiki/Haven's-Unofficial-Build-Of-Leon's-Dynamic-Pokemon-Expansion---Complete-FireRed-Upgrade-Rombase) for HUBOL's main page. HUBOL is short for "Haven's Unofficial Build of Leon's dynamic Pokémon expansion."

Credits: Defa and Invis

# Instructions

First, add this anchor in free space:
```
data.cfru.trainerslides[trainerID:data.trainers.stats lastMonSong:songnames firstMonDown<""> lastSwitchIn<""> lastLowHp<"">]1
```

## Legend
- `trainerID`: the Trainer from `data.trainers.stats`
- `lastMonSong`: the music played when the last Pokémon enters the battlefield
- `firstMonDown`: message shown after the first Pokémon faints
- `lastSwitchIn`: message shown when the last Pokémon enters the battlefield
- `lastLowHp`: message shown when the last Pokémon has less than or equal to 25% HP

## Notes
- You do not have to set the `lastSwitchIn` message if you set a music in `lastMonSong`: they are not tied together.
- If you set it to `mus_dummy` or to 65535, the background music will not change.
- Ideally, you should choose songs with names that start with "mus_vs" or "mus_rs." ("rs" means music from Ruby/Sapphire)

**Leave two FF bytes after the table to mark its end.**

To add a message, click on the "Create new data" button on the left; if you do not see this button when having the fields set to `<F7FFFFFF>`, then change them to `<null>`.

You do not have to set all three messages for each Trainer, you can choose to show only one or two messages. To not show a message, type `<null>` in the message field, or leave four FF bytes (shown as `<F7FFFFFF>` in red).

If a Trainer has only one Pokémon in party, the messages lastLowHp and firstMonDown will be shown, while lastSwitchIn will not be shown.

### Important
When creating any new message, type `\pn` at the end of the string: this makes the text stop during battle and wait for player input. If you do not add `\pn`, the message will disappear immediately as soon as the game finishes printing the text string. 

# Routine