With "Mechanic Dataset" we identify datasets for mechanics, conditions, targeters and triggers.

A Mechanic Dataset can look something like this

```json
    {
        "plugin": "MythicMobs",
        "class": "GlowEffect",
        "extends": "AuraMechanic",
        "implements": [
            "ITargetedEntitySkill"
        ],
        "name": [
            "effect:glow",
            "glow",
            "e:glow"
        ],
        "description": "Makes the target entity glow (like with the Glowing potion effect).  \nThis mechanic is also an [aura].\n\n> **[Glow API](https://www.spigotmc.org/resources/api-glowapi-1-9-1-10.19422/)** is required for minecraft version 1.16.\n\n> Please note that this mechanic is not actually giving the *glowing* effect in any form: it will just *look* like it. If you want to check against the presence of this mechanic, you must check against the presence of the applied aura (an [hasaura](/skills/conditions/hasaura) condition con do the trick, for instance)",
        "link": "https://git.lumine.io/mythiccraft/MythicMobs/-/wikis/Skills/Mechanics/glow",
        "attributes": [
            {
                "name": [
                    "auraname",
                    "buffname",
                    "debuffname"
                ],
                "type": "PlaceholderString",
                "description": "The name of the aura",
                "link": "https://git.lumine.io/mythiccraft/MythicMobs/-/wikis/Skills/Mechanics/glow",
                "default_value": "#glowing"
            },
            {
                "name": [
                    "audience"
                ],
                "type": "Audience",
                "description": "The [audience] of the glow effect",
                "link": "https://git.lumine.io/mythiccraft/MythicMobs/-/wikis/Skills/Mechanics/glow",
                "default_value": "nearby",
                "enum": "Audience"
            },
            {
                "name": [
                    "color",
                    "c"
                ],
                "type": "String",
                "description": "The [color] with which the entity will glow",
                "link": "https://git.lumine.io/mythiccraft/MythicMobs/-/wikis/Skills/Mechanics/glow",
                "default_value": "white"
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