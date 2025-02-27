An Enum Dataset identifies a set of values that mechanic's attributes or the likes can strictly be, and Scribe suggests completions for them accordingly.

An Enum Dataset is significantly more simple than a Mechanic one. For instance, take a look at the one for BarStyle

```json
{
    "SEGMENTED_10": {
        "description": "Splits the boss bar into 10 segments"
    },
    "SEGMENTED_12": {
        "description": "Splits the boss bar into 12 segments"
    },
    "SEGMENTED_20": {
        "description": "Splits the boss bar into 20 segments"
    },
    "SEGMENTED_6": {
        "description": "Splits the boss bar into 6 segments"
    },
    "SOLID": {
        "description": "Makes the boss bar solid (no segments)"
    }
}
```

## Syntax

An Enum Dataset is a json map, where each key of the map corresponds to a value of the enum. Each key is also associated with a map and some optional keys for it.

A complex example of what this could achieve is the [Particle Enum](https://github.com/Lxlp38/MythicScribe/blob/master/data/mythic/particles.json)

### description
The description of what that specific value of the enum does

### name
A list of other optional aliases for the enum's value

### attributes
A list of attributes the enums adds to each mechanic implementing it. The added attributes themselves can have enums, too.
The attributes have the exact same syntax to the [Mechanic Dataset's implementation of them](https://github.com/Lxlp38/MythicScribe/wiki/Mechanic-Datasets#attributes-section)