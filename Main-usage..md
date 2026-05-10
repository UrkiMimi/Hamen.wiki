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
fuck