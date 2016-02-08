in block storage there are 2 kinds of commands for working with media
read and write
the parameters sent are offset and length (and data to write)
offset - where to start writing
length - the length of the data to write

length can be constant - block size which means the driver or file system only allow working with whole blocks. For example to write 2 bytes we will have to read the whole block, change it and write it.

**block device** uses protocol scsi or iscsi and accepts commands using whole blocks only


most of the world uses databases to keep it’s data and not files as we are used to work with
as simple users. in a database the data is usually kept structured, meaning in an
organised format of tables and static columns. that means that it is very predictable in terms
of size and expected growth velocity.

a computer with an internal hard drive is the simplest form of **[DAS](http://en.wikipedia.org/wiki/Direct-attached_storage)** - direct attached storage
in DAS the relationship between computers and drives is 1..n
if we need to connect many drives to one computer, there isn’t room for them all, we install in 
the computer a SCSI card and connect the drives with cables

as drives can fail, the next development was a box with several drives and  a controller that
the computer connects to and not directly to every drive. the controller manages the usage,
checks that the drives are up etc.

later on **[RAID](http://en.wikipedia.org/wiki/RAID)** was invented. there are different levels that were developed over the years:

RAID 1 - writes the same data to 2 different drives, creating a backup and enabling faster
access to the data since we can now read from both

RAID 0 - uses striping which means writing half of the data to each of the drives.
gives better performance with no redundancy. for example if it needs to write “ABCD”
than drive A will have “AC” and drive B “BD”

RAID 0+1 or 1+0 - uses 4 drives, each pair is identical and we also use striping. we get 
good performance and a backup but the usability of drive is 1/2 (cost benefit)
later on a 5th drive was added - the hot spare. if one of the 4 drives stopped working the 
controller used that 5th drive instead.

RAID 5 - the controller calculates a parity for every piece of data so that given n-1 
characters from the data and the parity it can calculates  the missing character. it
writes the characters by order, 1 per drive, then the parity
we add a 5th drive for parity.
there is 4/5 usability, but we must remember that this calculation is expensive and slows
writing. we will sometimes have to recalculate the parity for a change of 1 character.
today we no longer have parity drive, the location changes all the time so that not all parity 
are lost if we lose a drive.
later on they went up to 12 drives per box - 8 HD, 2 parity and 2 hot spares, for example 
for RAID 6.

more on RAID levels [here](http://www.definethecloud.net/redundancy-1-raid-levels/)

later on it was also understood that the controller is not redundant and a second one was added
the 2 monitor each other and can be either active-active or active-passive
of course this process is endless and they can always add more boxes, electricity, cards etc
but now we can no longer connect everything to a single computer, as that is not redundant either
which means we no longer have DAS

**[SAN](http://en.wikipedia.org/wiki/Storage_area_network)** - storage attached network
(not the same as NAS - network attached storage)

SAN means that more than one computer is connected to the box. since a lot of connections are
needed, a network was added. the box and computers are all connected to that network.
sometimes we use special networks such as finer channel, but mostly ethernet is used which is
a type of standard. since latency is an issue the computers and the drive boxes should be near each other, usually in the same building.

 
**bandwidth or latency ?**
if i am offered 2 networks 
1 GB/sec
1000 GB/sec
which is better ?
it looks like the answer should be #2, but that isn’t always true. a second is a long time, and the behaviour of the network at that duration can be very different.
network 2 can pass 1000 GB but it can all arrive at the end of the second while network 2 can send
its 1 GB right in the beginning of the second. 
there are applications that are sensitive to latency and others that are sensitive to bandwidth
for example 
1) streaming is sensitive to bandwidth as it uses buffering and needs a lot of data
2) online gaming is sensitive to latency as it is critical that actions occur in real time
3) data bases are also latency sensitive because it is important to do many operations in a small 	amount of time, for example  lot of small write actions.
4) VMware is also sensitive to latency


***

**NooBaa** will be completely bandwidth oriented
and should be used for archiving, logging and streaming for example

***


the storage world is usually divided so that each service has either low latency or high capacity
as it is best to do one of them well then both average

**File**
a collection of bits
a file is a logical entity and usually has properties such as: name, size, modified date, permissions etc. 

**File System**
software used to manage files

example:
1.2MB floppy disk
the first action a user needs to do in order to work with those is format
format creates the FAT - file allocation table which holds file names and pointers to their location on the disk
the disk was actually divided to 2 parts, the FAT and the data. FAT had fixed size.
the file system communicated with the FAT.

deep format means it also write zeros in the drive on whatever was there

today when we connect a hard drive to windows it defines a space for meta data where the file with the pointers to the files on the drive sits. 
when we want to write a file the file system breaks the file into blocks and saves to the drive. somewhere in the file system there will be data that points to where the file is

**Folder** - a file that has pointers to other files
in most file systems every file has an entity called inode that contains all the file’s meta data
an inode usually has a fixed size and in many cases there are big inode files that contain many inodes in them. these are usually hidden files in the system.

when we share a folder, we give permission to make changes on files in that folder via network - that is NAS. **[NAS](http://en.wikipedia.org/wiki/Network-attached_storage)** lets us see file systems and work with them, sending commands on file level (read file, write file, delete file etc)

**SAN** on the other hand lets us see drives, and allows block actions (mostly). some1 else needs to write the file system to manage the drive.

Protocols to access file systems (NAS) are **[CIFS](https://technet.microsoft.com/en-us/library/cc939973.aspx)** for windows and **[NFS](http://en.wikipedia.org/wiki/Network_File_System)** for unix
Access should be in close range as they are latency sensitive

**LUN** - logical entity representing a hard drive

*  **[Thin provisioning](http://en.wikipedia.org/wiki/Thin_provisioning)** - means that the system theoretically saves room when we tells it to on the drive but doesn’t actually try to check if it has the space available until it needs to actually use it
*  **Thick provisioning** - actually saves the space in advance

**[WORM](http://en.wikipedia.org/wiki/Write_once_read_many)** - write once read many - meaning files are immutable

**object storage** - also a collection of bits but different from files. we cant rewrite parts of an object. there are no folders but instead there is an id that the user needs to know to access. 
example: was used mainly for health care until the cloud. it is not latency sensitive. 

**Summary**
* NAS - file storage uses protocols CIFS or NFS
* SAN - block storage uses protocols FS or SCSI
* Object - object storage uses protocols REST or HTTP


**SAN Server** - instead of using RAID, given 20-30 servers we install a software that produces SAN

**[SDS](http://en.wikipedia.org/wiki/Software-defined_storage)** - software defines storage 


***

**NooBaa** - software defined scalable distributed object storage that uses large number of nodes that are unreliable and malicious

***


the usual assumption in storage it that there are locked cages where the drives are located
and that no one can touch them
that is of course very expensive

we use nodes that we cannot trust so our data must be encrypted and have several copies



**competitors:**
* [Ceph](http://en.wikipedia.org/wiki/Ceph_%28software%29) - allows using block storage over object storage
* [Swift](https://wiki.openstack.org/wiki/Swift)

[NetApp](http://en.wikipedia.org/wiki/NetApp) and [EMC](http://en.wikipedia.org/wiki/EMC_Corporation) are more locked cages oriented