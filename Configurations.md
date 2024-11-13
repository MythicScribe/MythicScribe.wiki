Here you can learn about the extension's configurations functions

- [MythicMobs Files Recognition](#mythicmobs-files-recognition)
- [Syntax Highlighting](#syntax-highlighting)
- [Datasets](#datasets)
- [Features](#features)


## MythicMobs Files Recognition 

### `MythicScribe.alwaysEnabled`
Will make it so that every file in the scope is recognized as a mythicmobs one, enabling basic features for all of them (like syntax highlighting and skills/conditions completions and hovers)

### `MythicScribe.regexForMythicmobsFile`
The regex the file path must match at least once for the file to be recognized as a MythicMobs one, if `MythicScribe.alwaysEnabled` is not set to true

### `MythicScribe.regexForMobFile`
The regex the file path must match at least once for the file to be recognized as a Mob one

### `MythicScribe.regexForMetaskillFile`
The regex the file path must match at least once for the file to be recognized as a Metaskill one

### `MythicScribe.regexForItemFile`
The regex the file path must match at least once for the file to be recognized as an Item one





## Syntax Highlighting
### `MythicScribe.enableMythicScriptSyntax`
Whether the MythicSscript syntax (and custom language) should be enabled for every file that is recognized as a MythicMobs one





## Datasets
### `MythicScribe.minecraftVersion`
The extension can complete different kinds of datasets: those that are "version agnostic" and that depends on the version of the plugin (that will always be assumed to be the latest one) and those that depends on the minecraft version you are working on or, more specifically, the *paper* version you are working on. For instance, the datasets for each supported Material can change based on minecraft version.

Since the latest version of the plugin has always supported more than one minecraft version at any one time, the extension will also reflect that and provide paper-specific datasets for each supported MythicMobs version (as long as paper also provides javadocs for those versions)

By using this configuration, you can select from which version you want to source this kind of datasets. The extension must be restarted in order for this to take effect

### `MythicScribe.datasetSource`
Whether to source the datasets from the ones saved locally or from the GitHub repository. May or may not fail based on a series of factors, but if it *does* fail it will default to fetching the local datasets/the last sourced datasets.

Selecting GitHub will not always download the datasets, but it will do so only if a new commit has been made that modifies them. If that is the case, then the dataset will be downloaded and saved globally (globalState). If not, the datasets will be retrieved from globalState





## Completions
### `MythicScribe.enableFileSpecificSuggestions`
Whether to allow file-specific completions, like those for Mob files, Metaskill files and Item files

### `MythicScribe.disableAcceptSuggestionOnEnter`
If `editor.acceptSuggestionOnEnter` is enabled, this config will make make a popup appear prompting the user to disable it, since it can mess with a lot of the completions provided by the extension 

### `MythicScribe.attributeAliasUsedInCompletions`
When an attribute is being completed, you can choose if you want to see the "primary" one (`main`) which is, more often than not, a longer and more descriptive version among its aliases, or the `shorter` one among those. For instance, if an attribute had a "material, mat" aliases, using `main` would complete "material", and using `shorter` would complete "mat"





## Features
### `MythicScribe.enableShortcuts`
Whether to enable shortcuts 

### `MythicScribe.enableEmptyBracketsAutomaticRemoval`
Whether to enable the removal of empty curly brackets `{}` by moving the cursor past them