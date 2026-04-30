All of these tutorials are made by **MeKomoATuPrima**, and they were made using [pret/pokeemerald](https://github.com/pret/pokeemerald)'s bug-fix code segments.

# [EM/FR] How to fix trainer AI (Foresight and Odor Sleuth)
Trainer AI checks if its Pokémon is Ghost type or if it has high evasion, but it should check the opposing Pokémon, not itself.

1. Go to scripts.battle.ai.trainer and the CheckViability.

Search the address **2DD75D [EM]** or **1DB3A3 [FR]**.

2. You should see this code:

[EM]
```  get_type 1
  if_equal 7 <2DD77C>
  get_type 3
  if_equal 7 <2DD77C>
  if_stat_level_more_than user evasion positive_2 <2DD782>
  score -2
  goto <2DD78A>
```

[FR]
``` get_type 1
  if_equal 7 <1DB3C2>
  get_type 3
  if_equal 7 <1DB3C2>
  if_stat_level_more_than user evasion positive_2 <1DB3C8>
  score -2
  goto <1DB3D0>
```

**Change it to:**
[EM]
```  get_type 0
  if_equal 7 <2DD77C>
  get_type 2
  if_equal 7 <2DD77C>
  if_stat_level_more_than target evasion positive_2 <2DD782>
  score -2
  goto <2DD78A>`
```
[FR]
``` get_type 0
  if_equal 7 <1DB3C2>
  get_type 2
  if_equal 7 <1DB3C2>
  if_stat_level_more_than target evasion positive_2 <1DB3C8>
  score -2
  goto <1DB3D0>
```

**If you have edited Ghost to be special and Dark to be physical, their IDs are swapped, so change it to this instead:**

[EM]
```  get_type 0
  if_equal 17 <2DD77C>
  get_type 2
  if_equal 17 <2DD77C>
  if_stat_level_more_than target evasion positive_2 <2DD782>
  score -2
  goto <2DD78A>
```
[FR]
```  get_type 0
  if_equal 17 <1DB3C2>
  get_type 2
  if_equal 17 <1DB3C2>
  if_stat_level_more_than target evasion positive_2 <1DB3C8>
  score -2
  goto <1DB3D0>
```

The Pursuit (2DD845 in Emerald or 1DB48B in Fire Red) and Curse (2DD645 in Emerald or 1DB293 in Fire Red) scripts should also be modified in case you have edited Ghost to be special and Dark to be physical: just change every `if_equal 7` to `if_equal 11`. In case HMA doesn't let you edit Curse, just change 2DD648 and 2DD650 (Both in Emerald) or 1DB296 and 1DB29E (Both in Fire Red) from 07 to 11.