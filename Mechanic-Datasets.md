With "Mechanic Dataset" we identify datasets for mechanics, conditions, targeters and triggers.

A Mechanic Dataset can look something like this

```json
    {
        "plugin": "MythicMobs",
        "class": "AttributeMechanic",
        "extends": "SkillMechanic",
        "implements": [
            "ITargetedEntitySkill",
            "INoTargetSkill"
        ],
        "name": [
            "attribute",
            "setAttribute"
        ],
        "description": "Sets the base value of the targeted entity's [attribute][]",
        "link": "https://git.lumine.io/mythiccraft/MythicMobs/-/wikis/Skills/Mechanics/Attribute",
        "attributes": [
            {
                "name": [
                    "attribute",
                    "attr"
                ],
                "type": "String",
                "description": "The [attribute][] to set",
                "link": "https://git.lumine.io/mythiccraft/MythicMobs/-/wikis/Skills/Mechanics/Attribute",
                "default_value": "GENERIC_LUCK",
                "enum": "SpigotAttribute"
            },
            {
                "name": [
                    "amount",
                    "amt",
                    "a"
                ],
                "type": "PlaceholderDouble",
                "description": "The amount of the attribute",
                "link": "https://git.lumine.io/mythiccraft/MythicMobs/-/wikis/Skills/Mechanics/Attribute",
                "default_value": "0"
            },
            {
                "name": [
                    "duration",
                    "dur"
                ],
                "type": "PlaceholderInteger",
                "description": "The duration of the attribute",
                "link": "https://git.lumine.io/mythiccraft/MythicMobs/-/wikis/Skills/Mechanics/Attribute",
                "default_value": "0"
            }
        ]
    }
```

## Mechanic Section

### plugin
Use to identify with plugins implements the mechanic

### class
Used as a key to identify the mechanic. Can be used in the `extends` of other mechanic so make them inherit attributes from this one

### extends
From which mechanic this one should inherit attributes. The value must be that mechanic's class. The default attributes from each mechanic type can be inherited from
- Mechanics --> `SkillMechanic`
- Conditions --> `SkillCondition`
- Targeters --> `SkillTargeter`

### implements
The interfaces the mechanic implements. Will be used to determine if a given mechanic can be used with a given targeter and so on.  
Triggers also have a special implementation for them, as they are used to determine where a trigger can be used
- Anywhere --> `GeneralTrigger`
- From Mobs --> `MobTrigger`
- From Players --> `PlayerTrigger`
- From Items --> `ItemTrigger`
- From Archetypes --> `ArchetypeTrigger`

### name
The names/aliases for the mechanic

### description
The description for the mechanic. Uses markdown

### link
Documentation link for the mechanic

### attributes
The attributes for the mechanic


## Attributes Section

### name
The names/aliases for the attribute

### type
The datatype of the attribute (Integer, PlaceholderInteger, String and so on)

### description
The description for the attribute

### link
The link for the documentation of the attribute

### default_value
The default value of the attribute

### enum
What enum holds the possible values for the attribute, if any.  
Boolean types are automatically mapped.  
Possible enums are:
- `SOUND`
- `AUDIENCE`
- `EQUIPSLOT`
- `PARTICLE`
- `STATMODIFIER`
- `PAPERATTRIBUTE`
- `PAPERATTRIBUTEOPERATION`
- `BARCOLOR`
- `BARSTYLE`
- `DAMAGECAUSE`
- `DYE`
- `MATERIAL`
- `BLOCKFACE`
- `ENDERDRAGONPHASE`
- `DRAGONBATTLERESPAWNPHASE`
- `POTIONEFFECTTYPE`
- `WORLDENVIRONMENT`
- `ENTITYTYPE`
- `GAMEMODE`
- `SPAWNREASON`
- `ENCHANTMENT`
- `ITEMFLAG`

> You can specify the enum in any casing, as their detection is case-insensitive

## list
Whether the attributes accepts a list of values. Defaults to false if not present.  

## inheritable
Whether mechanics extending the one holding the attribute can inherit it. Defaults to true if not present.