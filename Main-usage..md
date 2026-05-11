The main module file contains functions for loading, editing, and exporting `Info.dat` and any beatmap you edit. 

## Map importing/exporting
Map importing and exporting is somewhat straight forward. The functions below help you import and export your maps inside your modfile. The older files will automatically be backed up with `.bak` files.


***


* ### `setup(importName, exportName)`
This function will set the import and export names inside a map file. While also importing the beatmap and info JSON (in `exData` and `infDat` respectively). **You must run this before importing any other optional modules.**

Example
```python
# init
from hamen.main import *
setup('ExpertStandard.dat', 'ExpertPlusStandard.dat')

from hamen.noodle import *
# rest of the modfile code.
```

* ### `export_diff()`
Exports your base difficulty file with the edits you made in your modfile. You should call this at the end of your file

* ### `export_infoDat()`
Exports any edits made to `Info.dat`. Also call this at the end of your modfile.

* ### `countUp()`
Prints an end message each time a map is exported (which is `GIVE IT UP FOR {counter}!!!!`). Once again call this at the end of your file.

## Info.dat edits
These are files that help with making edits to Info.dat without the need of editing it manually.


***


* ### `infoDat_addRequirement(array)`
Adds mod requirements to exported difficulty. This must be an array to work correctly.

Example:
```python
infoDat_addRequirement([
    "Noodle Extensions",
    "Chroma"
])
```

* ### `infoDat_addSuggestion(array)`
Same as `infoDat_addRequirement` but for suggested mods. Also must be an array to work properly.

Example:
```python
infoDat_addSuggestion([
    "Chroma"
])
```

* ### `infoDat_removeBaseMap()` [Unstable]
Removes the base map from being visible in Info.dat. Please use this when you are done charting your base difficulty! Also a bit unstable!

* ### `infoDat_settingsSetter()`
This allows you to force certain game options on the exported difficulty. Highly recommended you read the [Heck documentation](https://heck.aeroluna.dev/settings) when using this.

Example:
```python
infoDat_settingsSetter(player = dict(_advancedHud=True), cPLus = dict(_mainEnabled = False))
```

* ### `infoDat_setEditedVersion()`
Changes the last edited information to Hamen. 