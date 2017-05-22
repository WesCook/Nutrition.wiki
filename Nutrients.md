Nutrients act as unique food groups.  Each nutrient contains a list of foods which increases that nutrient upon consumption.

![Nutrition GUI](https://github.com/WesCook/Nutrition/blob/1.10/screenshots/gui.png "Nutrition GUI")

Nutrients are defined in the `/config/nutrition/nutrients` directory.  Each .json file defines a new nutrient.

```
{
    "name": "example",                // Unique nutrient ID
    "icon": "minecraft:milk_bucket",  // Item drawn in nutrient GUI
    "color": "a0d4f7",                // Hexadecimal color used to draw for nutrient bar
    "enabled": false,                 // Will this nutrient be active or not
    "food": {                         //
        "oredict": [                  // List of ore dictionary entries that are included in this nutrient
            "foodButter"              //
        ],                            //
        "items": [                    // List of item IDs for foods that are included in this nutrient
            "minecraft:golden_apple"  //
        ],                            //
        "cakes": [                    // List of Cake IDs that are included in this nutrient
            "minecraft:cake"          //
        ]                             //
    }
}
```

The `name`, `icon`, and `color` fields must be specified.  Other fields are optional, however at least one food category should be included.