Via the creation of Custom Datasets you can get autocompletions and hover information for mechanics, targeters, triggers and conditions (and related attributes) of your own making (or the making of other plugin devs).

More interestingly for the common mythic user is that, by using this feature, it is possible to add MetaSkills that are using skill parameters too, enabling you to have autocompletions for metaskills too.

# Making a Custom Dataset

## Creating the Dataset
In order to create a Custom Dataset, you will have to create a json document following the syntax of a [Mechanic Dataset](https://github.com/Lxlp38/MythicScribe/wiki/Mechanic-Datasets)

## Adding the Dataset
Once you have done, head over to Visual Studio Code and click on the Search Bar on top
![image](https://github.com/user-attachments/assets/74c4fd73-1b6e-41b8-9abc-7dec43ba9f4a)

Once you do, click on `Show and Run Commands`
![image](https://github.com/user-attachments/assets/2f25c83e-83ba-4daa-914f-9ff6cc0c4902)

Then write `addcustomdataset` and run the MythicScribe command with the same name
![image](https://github.com/user-attachments/assets/289da2a0-bbf2-4098-9208-56eddc91410d)

After this, from the same search bar you will be asked to select one of a set of options to finalize the operation
### Select the scope for which you want to add the custom dataset
- `Global` --> the dataset will be available on all vscode instances
- `Workspace` --> the dataset will be available only in the current workspace

### Select an element type
- `Mechanic` --> If the dataset you want to add is for mechanics
- `Condition` --> If the dataset you want to add is for conditions
- `Trigger` --> If the dataset you want to add is for triggers
- `Targeter` --> If the dataset you want to add is for targeters

### Select a source
- `Local File` --> you will be asked to select a json file on your computer. Its path will be then saved in memory and used to load the dataset. Take care to not move the file around after this, or to remove it from the list of datasets (explained below) and add it again after
- `Link` --> (Untested) you will be asked to provide a link to a web file. The return value of the web request must be the raw json file.

### Use the dataset
Aaaaand done! You will now be able to use the dataset whenever :D


## Removing a Custom Dataset
At some point in time, you may want to remove a dataset you previously added.

You can do so by heading to File>Preferences>Settings>(Whatever Scope you added the dataset to, with User being the Global scope)>`mythicscribe.customdatasets`

Then click on the "Edit in settings.json" link

And then you just have to remove the entry associated with the dataset you want to remove


## Examples

As you can see below, you can insert a Metaskill in a Custom Mechanic Dataset and use it by putting `skill:MetaskillIdentifier` as a name. "skill:MetaskillIdentifier" is a valid alias of "skill{s=MetaskillIdentifier}, and as such we can use it to put the name of the metaskill not as one attribute, but as the name of the mechanic itself, enabling us to easily add it via Custom Datasets

```json
[
    {
        "plugin": "Test",
        "class": "ExampleTestMechanic",
        "extends": "SkillMechanic",
        "implements": [
            "INoTargetSkill"
        ],
        "name": [
            "test1",
            "test2",
            "skill:testtest"
        ],
        "description": "Just a test, really.",
        "link": "https://github.com/Lxlp38/MythicScribe/wiki/Custom-Datasets",
        "attributes": [
            {
                "name": [
                    "aaaaaaa",
                    "b"
                ],
                "type": "Integer",
                "description": "This is a test attribute.",
                "link": "https://github.com/Lxlp38/MythicScribe/wiki/Custom-Datasets",
                "default_value": "1"
            },
            {
                "name": [
                    "c",
                    "d"
                ],
                "type": "String",
                "description": "This is a test attribute. Again!",
                "link": "https://github.com/Lxlp38/MythicScribe/wiki/Custom-Datasets",
                "default_value": "test"
            }
        ]
    },
    {
        "plugin": "Test",
        "class": "HelloThereMechanic",
        "extends": "SkillMechanic",
        "implements": [
            "INoTargetSkill"
        ],
        "name": [
            "skill:hellothere"
        ],
        "description": "Hello there!",
        "link": "https://github.com/Lxlp38/MythicScribe/wiki/Custom-Datasets",
        "attributes": [
            {
                "name": [
                    "e",
                    "f"
                ],
                "type": "Integer",
                "description": "This is a test attribute.",
                "link": "https://github.com/Lxlp38/MythicScribe/wiki/Custom-Datasets",
                "default_value": "1"
            }
        ]
    },
    {
        "plugin": "Test",
        "class": "GeneralKenobiMechanic",
        "extends": "SkillMechanic",
        "implements": [
            "INoTargetSkill"
        ],
        "name": [
            "skill:GENERALKENOBI",
        ],
        "description": "General Kenobi!",
        "attributes": [
            {
                "name": [
                    "g",
                    "h"
                ],
                "type": "Integer",
                "description": "This is a test attribute.",
                "default_value": "1"
            }
        ]
    }
]
```