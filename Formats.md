The heart of HexManiacAdvance rests in what data formats it's capable of understanding. These can be as simple as the text in the games, or as complex as compressed tilemaps that depend on tilesets and palettes elsewhere in the ROM. This page intends to list *all* the available formats, their specifier, and additional information about them.

# Text
## Pokemon Character Set
| | |
| - | - |
| Format Specifier: | ``` "" ``` |
| Example: | ``` ^"" ``` |

Most text in the game is formatted this way. The text ends with FF. The format can optionally end with a number when used in a table, which makes the text always use that many bytes.
![Pokemon Character Set example](https://i.imgur.com/d0wTxTR.png)
While most anchors require names, text is an exception: because there are just _so many_ blobs of text in the game, and often a pointer in a table will point to text, it's perfectly fine to have an anchor to text that is missing a name.

## ASCII
|                  |                               |
| ---------------- | ----------------------------- |
| Format Specifier:| ``` `asc`{length} ``` |
| Example:         | ``` ^data.header.romname`asc`32 ``` |

A little text in the header uses ASCII. The ASCII format is also included since many other types of files use it.

![ASCII example](https://i.imgur.com/A9xtpXB.png)

# Tables

Tables are extremely important, because they can contain related data of mixed length that can all be referred to together as a single element.

## Raw-Length Table
|                  |                               |
| ---------------- | ----------------------------- |
| Format Specifier | `[{element content}]{length}` |
| Example          | `pokenames[name""11]412`      |

Raw tables have a fixed length. You can extend them, but their length is just a simple number.

![Raw table example](https://i.imgur.com/aI0uRrh.png)

## Matched-Length Tables
|                  |                                               |
| ---------------- | --------------------------------------------- |
| Format Specifier | `[{element content}]{name}{+offset}{-offset}` |
| Example          | ``frontsprites[sprite<`lzs4x8x8`> uncompressedLength: index:]pokenames+28``       |

Matched-Length tables have a length that depends on another table. This effectively links the tables together, allowing HexManiacAdvance to know that the tables have related data. Note that tables can have a linked-length without the length being the exact same: there can be a `+` or `-` factor after the name.

![Matched Table example](https://i.imgur.com/GlnTPBp.png)

## Stream Tables
|                  |                                   |
| ---------------- | --------------------------------- |
| Format Specifier | `[{element content}]!{End Token}` |
| Example          | ``overworld.palettes[pal<`ucp4`> id:|h unused:]!0000000000000000``       |

Stream tables continue until the end token is found.

![Stream Table example](https://i.imgur.com/qujtr5h.png)

# Image formats

## Compressed Palettes

## Uncompressed Palettes

## Compressed Sprites

## Uncompressed Sprites

## Compressed Tilesets

## Uncompressed Tilesets

## Compressed Tilemaps

## Uncompressed Tilemaps

# Special use formats

## Level-Up moves

## Pokemon Trainer Teams

## Overworld Sprite Lists

