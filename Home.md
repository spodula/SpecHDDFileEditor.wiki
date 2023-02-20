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

## Reading and writing disk images to physical disks. 
You could in theory run the program directly on the disk as root (If your running Linux), although running a Java application as root is not really recommended. 

A safer way is to extract the disk image, edit this, then write it back. 

To do this, initially, you need some kind of converter for the disk. If you are using a physical IDE hard disk, you can get a USB adaptor from Ebay** to do this or simply plug the hard drive directly into a PC if your PC still supports it. 

** Other tat sellers exist..

If you are using an IDE->SD card adaptor on your speccy, that makes life a lot easier as SD card readers are cheap and if you have a laptop, you may have one already. an SD card is the method i use. 

## Reading and writing raw disk images (Windows):
There are a number of programs to do this. I would recommend Win32DiskImager

Downloadable here: https://sourceforge.net/projects/win32diskimager/

## Extracting and writing images from and to a disk (Linux):

Once the hardware is connected, use the command lsblk to give a list of connected disks. 
An example list is here: 

* NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
* sda      8:0    0   1.8T  0 disk 
* └─sda1   8:1    0   1.8T  0 part /data1
* sdb      8:16   0 894.3G  0 disk 
* ├─sdb1   8:17   0 891.7G  0 part 
* ├─sdb2   8:18   0   535M  0 part
* └─sdb3   8:19   0     2G  0 part 
* sdc      8:32   0 465.8G  0 disk 
* ├─sdc1   8:33   0 417.3G  0 part /
* ├─sdc3   8:35   0   7.6G  0 part /boot/efi
* └─sdc4   8:36   0  40.8G  0 part [SWAP]
* sdd      8:48   0 894.3G  0 disk 
* └─sdd1   8:49   0 894.3G  0 part /data
* sde      8:64   1   7.4G  0 disk 
* sr0     11:0    1  1024M  0 rom

This disk will probably be one of the ones prefixed with 'sd' (so sda, sdb, sdc, sdd and sde) in the above list. 
sda-sdd can then be excuded as they have partitions that can be identified by Linux, which leaves sde in my case. 

A way of checking this is to remove the drive and then run lsblk again. If you have removed your disk, it should disappear. 

#### Extracting a disk image:

Once you have identified the correct disk, to extract the image, use the dd command as follows:

`sudo dd if=/dev/sde of=filename.img status=progress`

replacing 'sde' with your disk as location above. 

This should leave you a file of the same size of the disk ready to use. 

#### Writing back a disk image:
Once your disk image is to your spec, to write a disk, you use the dd command again, but in reverse. 

`sudo dd of=/dev/sde if=filename.img status=progress`

replacing 'sde' with your disk as location above. 

Once it completes, it should then work.

## Important Notes to the above:
If you are writing a new image to a disk (IE, not one extracted from its originally), there are some gotchas to worry about. 

Disk geometries for disks below about 8Gb get more complicated. Above this limit, you can usually assume 16 heads and 63 sectors per track, with however many cylinders, but below that, it may actually be different. 
With this in mind, if you want to create a disk image targeting a physical disk below this, its probably better to initialise IDEDOS on the physical media, extract that to a file, and then use that, as the real geometry is stored in the IDEDOS system partition, and this will be used. 

Any files *created* by this app will have 16 heads and 63 sectors, which means if you write it to anything smaller than about 8Gb, your success may vary. 

I have however converted and written the Octocom +3 Workbench 2.3 disk image to an 8gb SD card. 