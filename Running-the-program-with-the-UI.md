## Usage (Using the UI):
Depending on how your java version (11+) is installed, you may just be able to double click on the JAR file. (Note, on Linux, you may need to right click on the icon and check the "Executable" flag)
 
If not, you can use the command line command: 
`  java -jar SpecHDDFileEditor.jar <filename>`

## Openning a disk image.

If a filename is not specified, use the File->open option, select the disk image to open. 
This disk should be either a RamSoft HDF file or a raw disk image for head drives, or a Amstrad DSK file, a Microdrive MDF, a TAP file or TR-DOS TRD/SCL file.

Note, Hard disk images will only understand a file a file with a IDEDOS system partition already installed.  
For floppy disks or tapes, it requires a valid supported filesystem.

## Create a new disk image
The "NEW" option on the file menu will create a file with a system partition  on it. 
If you have an uninitialised file, you should probably mount it in FUSE and use the +3e roms to initialise it. 

Once, a disk is loaded, the system partition is by default shown. You can either select the partition you want to edit from the box at the top or click on the partition in the list and select "Goto partition"

## Partition manipulation for hard disks

Partitions can be selected, deleted and created using the buttons at the bottom of the screen. In addition the default IDEDOS information
can be set in the top part of the screen. This is saved using the "Apply changes" button in this section.

All partitions are subject to the standard 16Mb maximum file size for partitions. They will also be created with 512 Dirents. 
Partition names must be unique.

In addition there is a "Shrink disk" option. This should be used with care, and should only be used on backups.

## Directory listings and manipulating files.

Once a partition is selected, the partitions' content will be displayed. 
The partitions can be examined using Properties or "Edit raw file" *, deleted (as +3DOS supports undeleting files, you can also undelete files) 

You can also import files by dragging them onto the directory, drag files out to disk or another instance of the program, 
Import entire other supported disks/tapes using the file -> import another disk method or export all the contents of a partition.

Note that on the partition page, there is an option to export all partitions of the disk to a folder structure.

Imports and exports can be hex dumps, images(where appropriate), Basic decoded text files, and Raw binary data/


