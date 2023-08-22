Sometimes you want to do a super-specific thing in a script that isn't supported by the basic commands. Things like opening the pokemon party menu to select a pokemon, diving/falling to a map beneath you, or interacting with the Daycare don't have their own dedicated commands. Instead, they all share the `special` command. [Here's a list of every available special](https://github.com/haven1433/HexManiacAdvance/blob/master/src/HexManiac.Core/Models/Code/scriptReference.md#specials).

# special vs special2

Most specials just do a thing and then continue the script. There is no result you need to check. You can use these specials with the `special` command.

Some specials need to return a result. For example, `GetPartyMonSpecies` needs to return the species of a specific pokemon in your party. The resulting species needs to be stored somewhere. These sorts of specials should be used with the `special2` command.

The only difference between `special` and `special2` is that `special2` asks you to include a variable, and the result of running the command will be stored in that variable.

```py
special2 0x800D GetPartyMonSpecies
# variable 0x800D now is set to a pokemon species
```

The documentation lists whether a special should be used with the `special` command or the `special2` command.
