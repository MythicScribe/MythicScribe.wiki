Via the creation of Custom Datasets you can get autocompletions and hover information for mechanics, targeters, triggers and conditions (and related attributes) of your own making (or the making of other plugin devs).

More interestingly for the common mythic user is that, by using this feature, it is possible to add MetaSkills that are using skill parameters too, enabling you to have autocompletions for metaskills too.

# Making a Custom Dataset

## Creating the Dataset
In order to create a Custom Dataset, you will have to create a json document following the syntax of a [Mechanic Dataset](https://github.com/Lxlp38/MythicScribe/wiki/Mechanic-Datasets) or an [Enum Dataset](https://github.com/Lxlp38/MythicScribe/wiki/Enum-Dataset)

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
- `Bundle` --> A special file that holds information as to where to fetch other datasets. Think of it as a treasure map
- `Enum` --> If the dataset you want to add it an enum one, AKA a list of possible values for mechanic's attributes and so on
- `Mechanic` --> If the dataset you want to add is for mechanics
- `Condition` --> If the dataset you want to add is for conditions
- `Trigger` --> If the dataset you want to add is for triggers
- `Targeter` --> If the dataset you want to add is for targeters

### Select a source
- `File` --> you will be asked to select a json file on your computer. Its path will be then saved in memory and used to load the dataset. Take care to not move the file around after this, or to remove it from the list of datasets (explained below) and add it again after
- `Link` --> (Untested) you will be asked to provide a link to a web file. The return value of the web request must be the raw json file.

### Use the dataset
Aaaaand done! Every time Scribe is activated, you will also be able to use the custom datasets you added alongside the default ones!


## Removing a Custom Dataset
At some point in time, you may want to remove a dataset you previously added.

For this, you can use the `MythicScribe.removeCustomDataset` command (the title being `MythicScribe: Remove Custom Dataset`) to remove one or multiple datasets from a scope of your choosing


## Creating a Bundle Dataset
As said before, a Bundle Dataset is a sort of "treasure map" that contains the locations of other datasets to import. Those datasets can have any source (File or Link) and be of any type Scribe can natively import: Mechanics, Targeters, Conditions... Enums and even other Bundles! 

You can create a Bundle Dataset by using the `Create Bundle Dataset` command to combine datasets you have already imported into a single bundle and generate a bundle json file, or you can write one such file by hand

#### Example Bundle 1: Bundle.json
```json
[
    {
        "elementType": "Mechanic",
        "pathOrUrl": "./test.json"
    },
    {
        "elementType": "Enum",
        "pathOrUrl": "./testenum.json"
    },
    {
        "elementType": "Bundle",
        "source": "Link",
        "pathOrUrl": "https://raw.githubusercontent.com/Lxlp38/LxMythicUtilities/refs/heads/main/Datasets/LxMythicUtilities_DatasetBundle.json"
    }
]
```
> You can specify a "File" Source to fetch dataset from a local json file.
> You can specify a "Link" source to fetch datasets from a link. The link must lead to a raw json object.  
>
> If the path starts with a `.`, it will be treated as a relative path, and will not require a source to be specified. For instance, "./test.json" and "./testenum.json" will be fetched from the same directory the bundle is in.
>
> When a path is detected as being relative, its source will be considered to be the same to the bundle's. So, if the bundle is a local file, the relative path will be calculated from the bundle's location on the machine. If the bundle is a link, the relative path will be appended to the bundle's link directory
>
>> Of course, you can add ".." and other/directories/toYourFile.json like you would do with any other relative path

#### Example Bundle 2: LxMythicUtilities_DatasetBundle.json
```json
[
    {
        "elementType": "Mechanic",
        "pathOrUrl": "./Mechanics/LxMythicUtilitiesMechanics.json"
    },
    {
        "elementType": "Enum",
        "pathOrUrl": "./Enums/LxMythicUtilities_Enum_TableMechanic_Mode.json"
    },
    {
        "elementType": "Enum",
        "pathOrUrl": "./Enums/LxMythicUtilities_Enum_UtilityChangeItemStack_Operation.json"
    },
    {
        "elementType": "Enum",
        "pathOrUrl": "./Enums/LxMythicUtilities_Enum_UtilityRelocationAlign_Mode.json"
    }
]
```
```
📦Datasets
 ┣ 📂Enums
 ┃ ┣ 📜LxMythicUtilities_Enum_TableMechanic_Mode.json
 ┃ ┣ 📜LxMythicUtilities_Enum_UtilityChangeItemStack_Operation.json
 ┃ ┗ 📜LxMythicUtilities_Enum_UtilityRelocationAlign_Mode.json
 ┣ 📂Mechanics
 ┃ ┗ 📜LxMythicUtilitiesMechanics.json
 ┗ 📜LxMythicUtilities_DatasetBundle.json
```
> This is the bundle that is being imported as a link from the Bundle.json Example.  
> While it could use absolute paths just as well, it is using relative paths for its links
>
> This means that it will work both if you import it like Bundle.json is doing, as a link, or if you clone the whole repository and import it as a local file, since the relative paths will resolve correctly in both cases 


## General Examples
As you can see below, you can insert a Metaskill in a Custom Mechanic Dataset and use it by putting `skill:MetaskillIdentifier` as a name. "skill:MetaskillIdentifier" is a valid alias of "skill{s=MetaskillIdentifier}, and as such we can use it to put the name of the metaskill not as one attribute, but as the name of the mechanic itself, enabling us to easily add it via Custom Datasets

You can find a more structured example [here](https://github.com/Lxlp38/LxMythicUtilities/tree/main/Datasets)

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
                "enum": "test,hello,world"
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