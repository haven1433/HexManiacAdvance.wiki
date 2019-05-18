Many other rom editing programs use an INI file to understand where everything is stored in the different base ROMs. You can even edit the INI file to tell the program where the data is stored if you moved it, or if you applied a patch that moved it. HexManiacAdvance does something similar using TOML files.

# Generating the TOML file
Instead of coming with a single settings file that is used with the program no matter which file is loaded, HexManiacAdvance gives each ROM you load its own matching TOML file. If you're in the habit of storing backups of your ROM between big changes, you should store the TOML file too - it's matched to the individual changes within your ROM.

When you first open a new ROM, a new file will be generated for in automatically. Instead of looking in set locations for all the data, HexManiacAdvance will dynamically search your ROM for useful data and automatically add names to important sections.