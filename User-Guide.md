# Main Interface

Once you load a file, the main interface has a few differences to other hex editors you would use.
* Instead of showing an ASCII representation off to the side, strings are recognized and translated inline.
* Pointers are shown as an address surrounded by angle braces. If the data is known, a name can be shown instead of an address.
* Locations being pointed to (anchors) have a small hat (^) next to them so you can easily see where data begins. You can right-click on the anchor to get a list of addresses that point to it.

# Tools

On the right edge of the application, you can find a list of tools. Each tool provides a rich editing experience for a specific type of data. Generally, tools support automatically moving data if the data grows to no longer fit at its current address.

## String Tool

Double-click on a string to automatically open the string tool. This tool's width matches the width of the game's dialog box for easy line management.
