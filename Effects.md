Effects are customizable potion effects that are applied based on nutrition levels.  They are applied if all the conditions of the effect are met.

Any potion that has been registered in the potion registry may be used.  For instance, `hungeroverhaul:wellfed` can be used if the [Hunger Overhaul](https://github.com/progwml6/HungerOverhaul) mod is loaded.  The `amplifier` field determines the strength of the potion.

Each effect specifies conditions which must be met for the potion to be applied.  The required nutrients must be within the threshold (between `minimum` and `maximum` values), and the effect must be enabled.

The `detect` field offers various modes to check against nutrition levels.  `detect=any`, for instance, will apply the potion effect if any nutrient is within the threshold.

Effects are defined in the `/config/nutrition/effects` directory.  Each .json file defines a new effect.

```
{
    "name": "example",                // Unique Effect ID
    "potion": "minecraft:strength",   // Potion's resource location (eg. fire_resistance)
    "amplifier": 0,                   // Potion strength
    "minimum": 75,                    // Minimum nutrition level to take effect
    "maximum": 100,                   // Maximum nutrition level to take effect
    "detect": "any",                  // Accepted values:
                                      //   'any': Any nutrient may be in the threshold
                                      //   'average': The average of all nutrients must be in the threshold
                                      //   'all': All nutrients must be in the threshold
                                      //   'cumulative': For each nutrient within the threshold, the amplifier increases by one
                                      //   'nutrient': A specific nutrient must be in the threshold (see below)
    "nutrient": "",                   // If detect=nutrient, this defines the nutrient ID checked against
                                      // If detect!=nutrient, this defines the nutrient ID that is excluded from other detection modes
    "cumulative_modifier": "1",       // Amount to increase the amplifier by for each cumulative effect
    "enabled": false                  // Will this effect be active or not
}
```

The `name`, `potion`, `amplifier`, `minimum`, `maximum`, and `detect` fields must be specified.

![Effects](https://github.com/WesCook/Nutrition/blob/1.10/screenshots/effects.png "Effects")