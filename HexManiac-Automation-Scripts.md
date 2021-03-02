# Background
When working in HexManiacAdvance, you may want to copy some data from one file to another. In another hex editor, you would just copy raw bytes and then paste the raw bytes into the new file. However, if you're not careful, this can overwrite existing data, or the data you're wanting to replace may be at a different location within the second file.

To help support this and other use cases (such as pasting into a file, or into a chat message, or into a spreadsheet), HexManiacAdvance does not copy raw bytes. Instead, it copies formatted data, which loosely matches the way the data is displayed. This means that as well as copying data, HexManiacAdvance needs to copy metadata. This allows for a number of intuitive scenarios to work the way you'd expect them to:
* Cut a block of text and paste it elsewhere in the same file. Pointers to that text will update automatically.
* Copy a few elements as a template and paste them on to the end of the same table. The table will expand (and possible repoint) and update any constants needed in the process.
* Deep copy to get a bunch of rows of data from a table of pointers. Then paste that data over some null pointers to automatically make new copies of the original, complete with formatting.

With all of these capabilities, adding on just a few extra metadata-related commands allows for a light-weight pseudo-scripting language with fairly intuitive properties. This gives rise to the idea of "paste-scripts" or automation scripts. These scripts can be typed in manually, or dropped from a file (see the [Scripts Directory](https://github.com/haven1433/HexManiacAdvance/tree/master/src/HexManiac.WPF/Scripts)). What follows is an explanation of the capabilities of automation scripts, going from the most basic to the most complex.

# Data
Raw content is interpreted as a raw byte, numbers, text, tuple, or enum, depending on the expected format of the selected byte. For example, if you were pasting into the trainer stats, you could paste:
```
Moves LEADER~2 129 117 "MISTY" "SUPER POTION" ???????? ???????? ???????? 0 - CheckBadMove TryToFaint CheckViability / 2 
```
To represent Misty's stats.
* `129 117` are interpreted as decimal numbers
* `"MISTY"` is interpreted as text. Note that the open quote is optional, but the close quote is required so that HMA knows to end the text and move to the next field.
* `"SUPER POTION" and `????????` are interpreted as enums for items. Note that items that have a space in the name must be wrapped in quotes so that the whole name is recognized as a single token. Quotes on other enums are optional.
* `- CheckBadMove TryToFaint CheckViability /` is recognized as a list of named bits. In this case, it's Misty's AI behaviors.

There are also tuples, raw hex, and a few custom formats that are used for mixed lists like the egg moves. But this is the basic format.

# Goto
Typing a `@` lets HexManiacAdvance know that what's coming is supposed to be interpreted as an address. This lets you easily jump around the file.
* `@720000` -> goto address 720000
* `@data.pokemon.names` -> goto the anchor named data.pokemon.names.
* `@data.pokemon.type.names/3` -> goto the name of type 3 (usually Poison).
* `@data.trainer.stats/brock` -> goto the first element in the data.trainer.stats table named "brock". If there's multiple elements with the same name, you can use the ~ character with a number to choose between them. See the MISTY data above for an example.
* `@data.pokemon.stats/charizard/type2` -> Goto charizard's second type (normally flying)

Already you can probably see how the combination of going to an address and writing some data allow for the creation of human-readable 'patch' files. This is the basic inspiration for HexManiac Automation scripts.

## Goto anchors that don't exist
If you try to go to an anchor that doesn't exist, the automation script will error. However, if you put () with a number after the anchor, the goto command can instead _create_ the anchor.
```
@thumb.FillNames(28)
```
Will go to `thumb.FillNames` if it exists, and if it doesn't, will find 0x28 bytes of freespace and create a new anchor there... and _then_ goto it.

## Follow pointers
If the current selection is a pointer, you can type `@{` to follow that pointer, and then `@}` to get back. This sounds a little strange, so here's an example:
```
@{ "The foe is struck\nwith a long tail,\nvines, etc." @}
```
This will follow a pointer, write some data, and then come back. This is useful when working with data that contains pointers where you don't care about the pointer, but you instead care about the data.

If the pointer is null, new data will be created with the correct format in freespace, and then the goto will happen as normal.

The `@{` and `@}` operators can be nested.

# Other commands

TODO