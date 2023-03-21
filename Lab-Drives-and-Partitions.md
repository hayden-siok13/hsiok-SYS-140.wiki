The objective of this lab was to explore the different ways that a systems file's and disks can be looked at and managed. We also explored a way to check to see where disks could be failing or having issues. 

Important Commands Used:
-To run the windows tool DISKPART; in the command terminal enter diskpart in the command line to open the tool.
-List Disk: lists the physical disks on a computer that aren't removable.
-List volume: this command will give the info on the Volume, Drive Letter(ltr), Drive Label, File System(Fs), Type, Size, Status< and Info.
-When picking a disk to focus on use the command "select disk #" filling in the number of the disk you want to select.
-From there the command "detail disk" can be used to get more information about the disk and disk type.
-You can select a volume using the command "select volume #" by filling in the # with the volume number.
-From there you can use the command "filesystems" to get information about the file type and allocation unit size of the selected volume.
-To troubleshoot problems that involve looking for issues with the file system and volumes on a drive, the command chkdsk ("check disk") can be use to check the disk for errors

Definitions:
-File System: is a method and data structure that he operating system uses to control how data is stored and retrieved. It is the way in which files are named and where they are placed.
-Physical Disk: It is the primary storage hardware/component within a computing device, with its uses being for storing, retrieving, and organizing data.
-Volume: is a named logical area of the physical disk, it serves as a type of container for the file system and provides a structure for accessing data. A volume can be thought of as a logical disk that is a single accessible storage area with a single file system.
-Partition: is a logical division of a disk that is treated as a separate unit by the operating systems and file systems. It is a section of the hard drive that is separated from other segments.
