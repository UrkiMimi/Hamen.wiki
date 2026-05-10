The main module file contains functions for loading, editing, and exporting `Info.dat` and any difficulty you edit. 

## Map importing/exporting
Right now, you must edit the `fileName` and `exportName` in the main module file to your base and export difficulties (I'm planning on changing this since it's confusing). The older files will automatically be backed up with `.bak` files.

### export_diff()
Exports your base difficulty file with the edits you made in your modfile. You should call this at the end of your file

### export_infoDat()
Exports any edits made to `Info.dat`. Also call this at the end of your modfile.

### countUp()
Prints an end message each time a map is exported (which is `GIVE IT UP FOR {counter}!!!!`). Once again call this at the end of your file.

## Info.dat edits
### infoDat_addRequirement(array)
Adds mod requirements to exported difficulty. This must be an array to work correctly.

Example:
```python
infoDat_addRequirement([
    "Noodle Extensions",
    "Chroma"
])
```

### infoDat_addSuggestion(array)
Same as `infoDat_addRequirement` but for suggested mods. Also must be an array to work properly.

Example:
```python
infoDat_addSuggestion([
    "Chroma"
])
```

### infoDat_removeBaseMap() [Unstable]
Removes the base map from being visible in Info.dat. Please use this when you are done charting your base difficulty! Also a bit unstable!

### infoDat_settingsSetter()
This allows you to force certain game options on the exported difficulty. Highly recommended you read the [Heck documentation](https://heck.aeroluna.dev/settings) when using this.

Example:
```python
infoDat_settingsSetter(player = dict(_advancedHud=True), cPLus = dict(_mainEnabled = False))
```

### infoDat_setEditedVersion()
Changes the last edited information to Hamen. 