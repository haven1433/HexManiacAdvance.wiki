This tutorial is meant to be a brief overview of the HexManiacAdvance user interface. It was written with version 0.3.7 in mind. It will introduce terms and concepts that will be useful throughout your time with HexManiacAdvance, but won't try and complete any specific task.

HexManiacAdvance supports editing any of the following English gba pokemon roms:
* Ruby 1.0
* Ruby 1.1
* Sapphire 1.0
* Sapphire 1.1
* FireRed 1.0
* FireRed 1.1
* LeafGreen 1.0
* LeafGreen 1.1
* Emerald

To simplify the tutorial, all the examples will be from FireRed 1.0. But the other games are equally supported.

# What is Hex?
Pokemon FireRed is 16 MB long, or 16777216 bytes. Each byte can have a value from `0` to `255`. These numbers are a bit unwieldy when written in base-10, where each digits in `0123456789`. Since computers work rather well with powers of 2, we can use the 16 digits in `0123456789ABCDEF` to store numbers in a way that's both more compact and easier to remember. By convention, these base 16 numbers (called hexadecimal) begin with a `0x` prefix, to help us remember that they're in base 16. With this information, we can write the length of the rom (16 MB) as 0x1000000. Each byte can now have a value that ranges from 0x00 to 0xFF.

[TODO Image]

# Exploring the HexContent: How to interpret the data you see.

Generally speaking, HexManiacAdvance is a **Hex Editor**. In the main body of the window (called the Hex Content), you can see individual cells, each with a single byte that ranges from 0x00 to 0xFF. The `0x` prefix is left off in these cells to make the values more compact.

However, even just in this initial view of the very beginning of the FireRed rom, you'll notice a few things about the values displayed in the Hex Content.

* **The values 00 and FF are displayed in a different color.** Many times the values `00` and `FF` have a special meaning to the game. To help you pick them out easier, they're displayed a bit differently, to help them stand out.
* **"POKEMON FIRE" and other text is readable.** In a few cases, HexManiacAdvance will display a formatted value in a cell instead of a raw hex value. These values tell you what the data in that cell actually *represents* in the game. You can still see the raw hex by selecting those bytes and looking in the bottom right corner of the application.

[TODO Image 2]

This second capability, the ability to interpret the value of bytes, is what makes HexManiacAdvance so powerful and useful.

Scrolling down just a little bit, you'll notice another set of formatted data: sets of four bytes, displayed in blue, wrapped in `<>` angle braces, with names inside. You can hover to see the full name.

[TODO Image 3]

These are called **Pointers**. A pointer is always 4 bytes long. These 4 bytes, instead of representing a value themselves, represent a link to another location in the rom. You can Ctrl+Click to follow the link, or double-click. 