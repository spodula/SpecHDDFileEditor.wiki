The project SpecHDDFileEditor is used to edit Hard drive images. 

## Downloading:
Download the latest version from the Github Release page: https://github.com/spodula/SpecHDDFileEditor/releases

## Usage (Using the UI):
Depending on how your java version (11+) is installed, you may just be able to double click on the JAR file. (Note, on Linux, you may need to right click on the icon and check the "Executable" flag)
 
If not, you can use the command line command: 
`  java -jar SpecHDDFileEditor.jar <filename>`

If a filename is not specified, use the File->open option, select the disk image to open. 
This disk should be either a RamSoft HDF file or a raw disk image for head drives, or a Amstrad DSK file, a Microdrive MDF, or TR-DOS TRD/SCL file.

Note, Hard disk images will only understand a file a file with a IDEDOS system partition already installed.  
For floppy disks, it requires a valid CPM, microdrive or Tr-DOS filesystem.

The "NEW" option on the file menu will create a file with a system partition  on it. 
If you have an uninitialised file, you should probably mount it in FUSE and use the +3e roms to initialise it. 

Once, a disk is loaded, the system partition is by default shown. You can either select the partition you want to edit from the box at the top or click on the partition in the list and select "Goto partition"

## Usage (With a script):
Scripting can only be done from the command line. You need to run the following command
'java -jar HDDFileEditor.jar script=<script file>

[[More details on scripting]]

[[Using with physical disks]]
