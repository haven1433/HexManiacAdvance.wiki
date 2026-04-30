All of these tutorials are made by **MeKomoATuPrima**, and they were made using [pret/pokeemerald](https://github.com/pret/pokeemerald)'s bug-fix code segments.

# [EM/FR] How to fix trainer AI (Foresight and Odor Sleuth)
Trainer AI checks if its Pokémon is Ghost type or if it has high evasion, but it should check the opposing Pokémon, not itself.

1. Go to scripts.battle.ai.trainer and the CheckViability.

Search the address **2DD75D [EM]** or **1DB3A3 [FR]**.

2. You should see this code:

[EM]
```  
  get_type 1
  if_equal 7 <2DD77C>
  get_type 3
  if_equal 7 <2DD77C>
  if_stat_level_more_than user evasion positive_2 <2DD782>
  score -2
  goto <2DD78A>
```

[FR]
``` 
  get_type 1
  if_equal 7 <1DB3C2>
  get_type 3
  if_equal 7 <1DB3C2>
  if_stat_level_more_than user evasion positive_2 <1DB3C8>
  score -2
  goto <1DB3D0>
```

**Change it to:**
[EM]
```  
  get_type 0
  if_equal 7 <2DD77C>
  get_type 2
  if_equal 7 <2DD77C>
  if_stat_level_more_than target evasion positive_2 <2DD782>
  score -2
  goto <2DD78A>`
```
[FR]
``` 
  get_type 0
  if_equal 7 <1DB3C2>
  get_type 2
  if_equal 7 <1DB3C2>
  if_stat_level_more_than target evasion positive_2 <1DB3C8>
  score -2
  goto <1DB3D0>
```

**If you have edited Ghost to be special and Dark to be physical, their IDs are swapped, so change it to this instead:**

[EM]
```  
  get_type 0
  if_equal 17 <2DD77C>
  get_type 2
  if_equal 17 <2DD77C>
  if_stat_level_more_than target evasion positive_2 <2DD782>
  score -2
  goto <2DD78A>
```
[FR]
```  
  get_type 0
  if_equal 17 <1DB3C2>
  get_type 2
  if_equal 17 <1DB3C2>
  if_stat_level_more_than target evasion positive_2 <1DB3C8>
  score -2
  goto <1DB3D0>
```

The Pursuit (2DD845 in Emerald or 1DB48B in Fire Red) and Curse (2DD645 in Emerald or 1DB293 in Fire Red) scripts should also be modified in case you have edited Ghost to be special and Dark to be physical: just change every `if_equal 7` to `if_equal 11`. In case HMA doesn't let you edit Curse, just change 2DD648 and 2DD650 (Both in Emerald) or 1DB296 and 1DB29E (Both in Fire Red) from 07 to 11.

# [EM/FR] How to fix trainer AI (Sandstorm and Hail checks during semi-invunerable moves)

From the pokeemerald repo: "The scripts for checking type-resistance to weather for semi-invulnerable moves are swapped. The result is that the AI is encouraged to stall while taking damage from weather."

The way to fix this is going to address **2DDA3D [EM]** or **1DB677 [FR].** You will see:

[EM]
``` 
  if_status target 128 <2DDAAC>
  if_status2 target 0x10000000 <2DDAAC>
  if_status3 target 4 <2DDAAC>
  get_weather
  if_equal 3 <2DDA6D>
  if_equal 2 <2DDA88>
  goto <2DDA98>
```
[FR]
```   
  if_status target 128 <1DB6E6>
  if_status2 target 0x10000000 <1DB6E6>
  if_status3 target 4 <1DB6E6>
  get_weather
  if_equal 3 <1DB6A7>
  if_equal 2 <1DB6C2>
  goto <1DB6D2>
```

Just swap the addresses in the if_equals:

[EM]
```  
  if_status target 128 <2DDAAC>
  if_status2 target 0x10000000 <2DDAAC>
  if_status3 target 4 <2DDAAC>
  get_weather
  if_equal 3 <2DDA88> 
  if_equal 2 <2DDA6D>
  goto <2DDA98>
```
[FR]
```  
  if_status target 128 <1DB6E6>
  if_status2 target 0x10000000 <1DB6E6>
  if_status3 target 4 <1DB6E6>
  get_weather
  if_equal 3 <1DB6C2>
  if_equal 2  <1DB6A7>
  goto <1DB6D2>
```

# [EM/FR] How to fix trainer AI (Façade)
Normally, trainer AI checks if the target is statused to use Façade, but it should check if the user is statused.

Go to address **2DDAF7 [EM]** or **1DB731 [FR]**, and change 00 to 01.

The script goes from

[EM and FR]
``` 
  if_not_status target 216 <section0>
  score 1
  end
```

To

[EM and FR]
``` 
  if_not_status user 216 <section0>
  score 1
  end
```