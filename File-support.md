# Details of what is supported and what isn't.

This page shows what features of particular disk/tape types are supported as some are not feature complete.

### HDF/RAW hard drive files
* +3DOS partitions are fully supported.
* Swap partitions can be examined
* SYSTEM partitions can be modified

All other partition types can only be examined as Raw files.

### +3 Disk files (.DSK)
* +3DOS and CPM filesystems are fully supported.
* Bootsectors can be examined

No other partition types are supported

The program will fall back to a raw mode if it cant access it as +3DOS (EG, copy protected disks)

### TR-DOS (Betadisk and Beta128) files (.TRD, .SCL)
* Supports both 40/80 track and 1/2 head disks. 
* Supports all file types, but treats anything except for "B" and "D" types as Code files.

### MGT (+d/Disciple/Samdos) (.mgt) files
* Supports only ZX basic, array, code, Snapshot (48 and 128), SCREEN and EXE files.

Does **NOT** support ZX Microdrive, Special, opentype, Uni-dos, any Sam or EDOS/HDOS files types.
It will fallback to treating these files as CODE for display purposes. You can still delete these files.

### Microdrive (MDF) files
* Full support for MDF files.

### TAP (tape) files
* Full support for TAP files.

### TZX (raw tape) files
* Will only decode standard speed header blocks and Turbo header blocks.

Complex encoding schemes like Speedlock or Alkatraz are not supported.
All other header blocks can be viewed, moved in the file, but not edited or added.

Some of the text types like MESSAGE and ARCHIVEINFO will be added later.




