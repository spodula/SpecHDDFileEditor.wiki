Simple scripting can only be done from the command line. 
The command 

'java -jar HDDFileEditor.jar script=<script file>'

starts a script.

Any line beginning with the '#'character is ignored as are blank lines.

# Script commands:

## Load
load [file]

Load a disk file. This command understands the same disk types as the main program. 

## New
### New partition [name] [type] [sizeMB]

This function only applies to IDEDOS Hard disks.  

* Name: Name of the partition
* type: Partition typeID number. (2=SWAP and 3=+3DOS  are probably the main useful one. You can create others, but good luck on getting them to do anything)
* SizeMB: Size of the partition in whole Mb (Anything >16 will be rounded down to 16)

### New [disktype]
This function allows the creation of raw disks. They will be initialised with the default filesystem if floppy/Microdrive, and an IDEDOS system with only the default PLUSIDEDOS entry for hard drives.

#### NEW [HDF8|IMG8|HDF16|IMG16] [c] [h] [s] [Targetfile]
This creates either a Ramsoft HDF disk or a raw disk image in either 8 or 16 bit format. CHS are the disk parameters.
Its probably best to stick to using h=16 and s=63 and just vary the C value. these values will give approximately 1Mb for each value of C

#### NEW [DSK|EDSK] [Targetfile]
This creates an initialised Amstrad/Sinclair 173K disk in either simple or Extended format.

#### NEW MDF [label] [targetfile]
This creates an initialised 128K microdrive cartrage.

#### NEW TRD [40|80] [1|2] [Label] [Filename]
This creates an initialised TR-DOS disk with the specified heads and tracks.

* tracks: 40 or 80. Note, anything other than "80" will default to 40.
* heads: 1 or 2. Note, anything other than 2 will default to 1.

#### NEW TAP [filename]
Creates a blank TAP file. 

## Show
After the script is complete, show the disk. (default is to just close)

## Select
Select a named partition.

By default, for HDD files, no partition will be selected. For floppy and microdrive files, the data partition will be default selected, so this is unnecessary. 

## Cat [wildcard]
Get a catalogue of the currently selected partition. Wildcards optional.

## Delete [wildcard|name]
Delete the named file(s). Wildcards can be used.

## Rename [from] [to]
Rename one file to another file.

## Add [file] [targetname] [type] [Params]
Add a file to the partition.

* file: Filename
* targetname: Filename on the disk
* Type:
1. text - Basic as text
2. image - Image file as Screen$
3. NumArray - Numeric array
4. ChrArray - Character array
5. Code
* Params: 
> codeload=[address] Specify the load address for CODE files. 
>
> variable=[X] Specify the name of the variable for filesystems that support it.
>
> line=[line] Specify the line start number for BASIC files
>
> bw=[true|false] When encoding images, treat as black/white or colour
>
> intensity=[0..100] When encoding images, % intensity where a colour is decided to be light rather than dark.
>
> arraylinelimit=[number] Number of columns/rows encountered in CSV files before deciding enough is enough.
 
## Export [targetfolder] [wildcard] [type]
Export file from the partition

* targetfolder: The default folder to place the files.The filename will be the same as the filename on the partition.
* wildcard: File(s) to exported from the partition. Can be single or multiple.
* type: how to treat the file on export.
>  raw       - Raw binary file in the data
>
>  rawheader - Raw binary file in the data Along with any Microdrive or +3DOS header
>
>  hex       - Hex dump of the file
>
>  asm       - A Disassembly of the file
>
>  astype    - For Basic - Text file, Array - CSV file, code length 6912 - PNG file, All others, Hex

