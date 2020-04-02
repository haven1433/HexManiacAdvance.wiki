Many other rom editing programs use an INI file to understand where everything is stored in the different base ROMs. You can even edit the INI file to tell the program where the data is stored if you moved it, or if you applied a patch that moved it. HexManiacAdvance does something similar using TOML files.

Instead of coming with a single settings file that is used with the program no matter which file is loaded, HexManiacAdvance gives each ROM you load its own matching TOML file. If you're in the habit of storing backups of your ROM between big changes, you should store the TOML file too - it's matched to the individual changes within your ROM.

# Generating the TOML file
When you first open a new ROM, a new file will be generated for in automatically. Instead of looking in set locations for all the data, HexManiacAdvance will dynamically search your ROM for useful data and automatically add names to important sections. See [[List of Auto Anchors]] for a list of all the data HexManiacAdvance will find automatically.

If you open a ROM and some of the data found is clearly wrong, please open an issue. There are far too many ROMs for one person to test them all, but if problems are shared, then the auto-search algorithm can be improved.

The auto-search is only done if there is no TOML file. Once completed, a TOML file is generated, and you can modify it / add to it to your liking. 

# A sample TOML file

```
[[NamedAnchors]]
Name = '''GameTitle'''
Address = 0x0000A0
Format = '''`asc`12'''

[[NamedAnchors]]
Name = '''GameCode'''
Address = 0x0000AC
Format = '''`asc`4'''

[[NamedAnchors]]
Name = '''MakerCode'''
Address = 0x0000B0
Format = '''`asc`2'''

[[NamedAnchors]]
Name = '''RomName'''
Address = 0x000108
Format = '''`asc`32'''

[[NamedAnchors]]
Name = '''movenames'''
Address = 0x247094
Format = '''[name""13]355'''

[[NamedAnchors]]
Name = '''pokenames'''
Address = 0x245EE0
Format = '''[name""11]412'''

[[NamedAnchors]]
Name = '''trainerclassnames'''
Address = 0x23E558
Format = '''[name""13]108'''

[[NamedAnchors]]
Name = '''abilitynames'''
Address = 0x24FC40
Format = '''[name""13]78'''

[[NamedAnchors]]
Name = '''types'''
Address = 0x24F1A0
Format = '''^[name""7]18'''

[[NamedAnchors]]
Name = '''items'''
Address = 0x3DB028
Format = '''[name""14 index: price: holdeffect: description<> keyitemvalue. bagkeyitem. pocket. type. fieldeffect<> battleusage:: battleeffect<> battleextra::]375'''

[[NamedAnchors]]
Name = '''pokestats'''
Address = 0x254784
Format = '''[hp. attack. def. speed. spatk. spdef. type1.types type2.types catchRate. baseExp. evs: item1:items item2:items genderratio. steps2hatch. basehappiness. growthrate. egg1. egg2. ability1.abilitynames ability2.abilitynames runrate. unknown. padding:]pokenames'''

[[NamedAnchors]]
Name = '''abilitydescriptions'''
Address = 0x24FB08
Format = '''[description<>]abilitynames'''

[[NamedAnchors]]
Name = '''movedata'''
Address = 0x250C04
Format = '''[effect. power. type.types accuracy. pp. effectAccuracy. target. priority. more::]movenames'''

[[NamedAnchors]]
Name = '''eggmoves'''
Address = 0x25EF0C
Format = '''`egg`'''

#################################

```

Each named anchor provides a name and a format to a section of data. As you use the editor and add more sections of useful data, the number of named anchors will increase. For more information on anchors, see [[Pointers-and-Anchors]].