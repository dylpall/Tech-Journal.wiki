### Introduction to Memory  
The  main  purpose  of  a  computer  system  is  to  execute  programs.  
* Main memory is usually too small to store all needed programs and data permanently.  
* Main  memory  is  a  volatile  storage  device  that  loses  its  contents  when  power  is turned off or lost.  
The main purpose of secondary storage is to be able to hold very large amounts of data for a long period of time.  

## Disks  
**The operating system is responsible for using hardware efficiently. Disk drives needs a fast access time and disk bandwidth.**  
Disks provide the structure of secondary storage coming in multi-platter disk packs and have the following features:
* Each platter is divided into several tracks. 
* Each track has several sectors.
* Each platter has two surfaces.
* A cylinder is the set of tracks, which are at the same track position on all disk surfaces.  
* The numbers of bytes/sector, tracks/platter and sectors/track vary among disk types. 
* To access a sector one must know the drive number, track/cylinder, surface and sector.
* A sector is the smallest data section that can be read/written to on a block device.  

**Disk Bandwidth** - the total number of bytes transferred, divided by the total time between the first request for service and the completion of the last transfer.
### Disk Space
Disks have a set block size and their file system allocates disk space by each block. Allocating disk space by the block will always result in some internal fragmentation. Generally, larger blocks result in more fragmentation and smaller blocks means more disk work. Files must be allocated by portions of disk space for storage. There are two main problems:
* Efficient utilization of disk space.
* Speed of access to files.  

**There are 3 common methods: chained (linked), contiguous, and indexed.**

## Calculating Access Time
**Seek Time** - Time taken to move the read/write head to required track or cylinder, including start-up and settle-down times. Average seek times is about 5-10ms.  
**Latency Time** - time taken for the disk to spin around so that the required sector is under the head. Hard disks rotate at an average speed of 5,400-10,000+ RPM (rotations per minute). If a disk has an average RPM of 10,000, it's average revolution is around 6ms.
**Transfer Time** - the time it takes to transfer the data from disk to main memory.

## Free Space List
As files are deleted and created, different areas of the disk are occupied or freed. The disk manager must always be keeping track of this free space list.

## Bit Map/Bit Vector
Each disk block is represented by 1 bit. 1s indicate "occupied", 0s indicate "free". With this knowledge, if only blocks 2, 3, 4, and 5 were free the bit vector would be 11000011111. While bitmaps make finding contiguous blocks of free memory easy the bitmaps can be typically large enough for a disk of today’s proportions. Also searching a bitmap can be quite inefficient.  

## Linked List
A pointer is kept to the first free block which points to the next free block and so on until last free block points to NULL. If block 2, 3, 4 and 5 were free, then the head pointer would point to block 2, which would then point to block 3, then block 4, and lastly block 5, but after that 5 would point to NULL.  

## Free Sequence List
Typically free disk blocks are in a contiguous chunk. We only need to keep a pointer to the first free block of each sequence and record the number of blocks in the sequence. This can be used for any allocation method, but it's really particularly efficient for contiguous allocation. It can be easily stored however, it does lead to disk fragmentation.