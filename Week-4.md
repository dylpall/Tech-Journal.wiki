# Introduction to Memory  
The  main  purpose  of  a  computer  system  is  to  execute  programs.  
* Main memory is usually too small to store all needed programs and data permanently.  
* Main  memory  is  a  volatile  storage  device  that  loses  its  contents  when  power  is turned off or lost.  
The main purpose of secondary storage is to be able to hold very large amounts of data for a long period of time.  

# Disks  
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
## Disk Space
Disks have a set block size and their file system allocates disk space by each block. Allocating disk space by the block will always result in some internal fragmentation. Generally, larger blocks result in more fragmentation and smaller blocks means more disk work. Files must be allocated by portions of disk space for storage. There are two main problems:
* Efficient utilization of disk space.
* Speed of access to files.  

**There are 3 common methods: chained (linked), contiguous, and indexed.**

# Calculating Access Time
**Seek Time** - Time taken to move the read/write head to required track or cylinder, including start-up and settle-down times. Average seek times is about 5-10ms.  
**Latency Time** - time taken for the disk to spin around so that the required sector is under the head. Hard disks rotate at an average speed of 5,400-10,000+ RPM (rotations per minute). If a disk has an average RPM of 10,000, it's average revolution is around 6ms.
**Transfer Time** - the time it takes to transfer the data from disk to main memory.

# Free Space List
As files are deleted and created, different areas of the disk are occupied or freed. The disk manager must always be keeping track of this free space list.

# Bit Map/Bit Vector
Each disk block is represented by 1 bit. 1s indicate "occupied", 0s indicate "free". With this knowledge, if only blocks 2, 3, 4, and 5 were free the bit vector would be 11000011111. While bitmaps make finding contiguous blocks of free memory easy the bitmaps can be typically large enough for a disk of today’s proportions. Also searching a bitmap can be quite inefficient.  

# Linked List
A pointer is kept to the first free block which points to the next free block and so on until last free block points to NULL. If block 2, 3, 4 and 5 were free, then the head pointer would point to block 2, which would then point to block 3, then block 4, and lastly block 5, but after that 5 would point to NULL.  

# Free Sequence List
Typically free disk blocks are in a contiguous chunk. We only need to keep a pointer to the first free block of each sequence and record the number of blocks in the sequence. This can be used for any allocation method, but it's really particularly efficient for contiguous allocation. It can be easily stored however, it does lead to disk fragmentation.

# Disk Space Allocation Methods
## Contiguous Allocation
- Each file is allocated contiguous disk blocks. For each file, the device directory contains the location of its starting block and the number of blocks.
- At  any  time  a  disk  is  made  up  of  allocated  and  free  sequences  of  blocks.  Free  block 
sequences  are  called  holes.  The  dynamic  allocation  problem  is  that  of  finding  the  most 
suitable hole for a file of size n blocks.  
**First Fit** - allocates the _first_ hole that fits the file.  
**Best Fit** - allocates the _smallest_ hole that fits the file.  
**Worst Fit** - allocates the _biggest_ hole that fits the file.  
Contiguous allocation has more problems too. The file's size has to be known. Most of the time, though, this cannot be predicted in advance. Therefore, as a file expands, it might need to move about the disk quite a bit to locate a space big enough for its increased size. Over-allocating space to accommodate growth leads to internal fragmentation and the extra space may never be utilized.

## Chained (Linked) Allocation
The area of a file is a linked list of blocks. Pointers to the first and last blocks are kept. Each block identifies the one after it. The device directory for each file just includes the location of its starting block. The access must start at the beginning and follow the pointers in order to access a random block, or any individual block inside the file. It is simple to locate storage for documents. Blocks are selected from the list of available space and connected to the preceding blocks. No external fragmentation exists.

## Indexed Allocation
Contiguous allocation's external fragmentation and file growth issues are resolved by linked allocation. However, it also creates several new issues, chief among them being no direct access and dispersed block pointers. Both of these issues are resolved by indexed allocation without the drawbacks of contiguous allocation. All block pointers of a file are gathered into it's _index block_ (an array of pointers to blocks stored on disk).The _ith_ entry is the pointer of the _ith_ block.  

## Disk Scheduling
There will be a lot of I/O requests for a single disk. The worst performance is what we will experience if requests are chosen at random. To plan the servicing of disk I/O requests, various techniques are available.  

**FCFS** - first come first serve, the I/O requests are served in the order they can reach.  
**SSTF** - shortest-seek-time-first, selects the request with the minimum seek time from the current head position.  

**SCAN Scheduling** - The disk arm starts at one end of the disk, and moves toward the other end, servicing requests until it gets to the other end of the disk, where the head movement is reversed and servicing continues.  
**Circular Scan** - also known as a C-scan, when the head moves from one end of the disk to the other taking requests along the way. Once it reaches the other end however, it instantly returns to the start of the disk without taking requests on the way back.
**Circular Look** - or a C-look, an arm that only goes to the last request in each direction, then reversing the direction immediately without going to the end of the disk first.

# Storage Devices Overview
Holds data; keeping photos, videos, PDFs, word processing documents, spreadsheets. Most data is stored on optical media, flash media, and magnetic media such as hard drives. Data can also be stored inside the "cloud." Meaning some storage is provided through the internet, like Amazon, Google, Microsoft, etc.

# Hard Drive Overview
Hard drives store more data than flash drives and move data faster than tape drives. Hard drives can be mounted inside the computer case or externally with a USB. Nowadays hard drives can get up into the Terabyte sizes, but hard drives are always being updated. Hard drives come in all shapes and sizes.  

# SSD Overview
SSDs, or solid state drive, use DRAM (old) or nonvolatile flash memory (new). SSDs eliminate the difficult part of hard drive malfunctioning: moving parts. SSDs usually use flash memory which can be low heat producing, reliable, quiet, secure, long-lasting, and fast.  
SSDs are found in every device, cell phone, desktops, laptops, etc.  
SSDs are used in multiple areas like:  
* Medical - CRT/MRI image storage, monitoring equipment, portable devices
* IT - video surveillance, wireless base stations, security appliances
* Industrial - robotic systems, test equipment, manufacturing devices
* Automotive - diagnostics, store safety information, store travel statistics
A difference between mechanical hard drives and SSDs is how the data is actually written. For a SSD to write data, it may have to erase some data, move data, then write the information to memory.

**Write amplification** - the minimum amount of memory storage space affected by a write request.  
**Wear leveling** - a technique used to erase and write data using all of the memory blocks instead of the same memory blocks repeatedly.  

# Hard Drive Interfaces Overview
Believe it or not hard drives also have rules to follow.
* number of heads on the drive
* what commands the drive responds to
* cables used with the drive
* number of data bits transferred at a time  

**MTBF** - mean time between failures, the average number of hours it will take before a drive fails
**These rules make up what's called: an interface**  
2 Major hard drive interfaces:  
**IDE** - integrated drive electronics  
**EIDE** - enhanced IDE  
Both are parallel architectures, meaning multiple bits are sent over multiple paths.  

# File Systems
**Cluster** - smallest amount of space reserved for one file and is made up of specific number of sectors.  
**Sector** - each track is separated into sectors with the circle divided into smaller parts. Each sector normally holds 512 bytes.  
**Cylinder** - one corresponding track on all surfaces of a hard drive  

# Fault Tolerance
Fault tolerance is the ability to continue functioning after a hardware or software failure.
**Drive array** - using two or more hard drives configured for speed, redundancy, or both.
**RAID** - redundant array of independent disks, allowing reading from and writing to multiple hard drives for larger storage areas, better performance, and fault tolerance  

**RAID Steps:**
1. Ensure that the motherboard ports that you want to use are enabled.  
2. Ensure that you have RAID drivers for the hard drives used in the RAID.  
3. Physically install and cable the hard drives.  
4. Enter BIOS/UEFI and enable RAID.  
5. Configure RAID in BIOS/UEFI or through a special key sequence to enter the RAID BIOS configuration.  
6. Install Windows on a RAID, using the Custom (Advanced) Installation option.  

***

**Do you think adding more platters to a hard drive increases or decreases its mean time between failures (MBTF)?**  
I think it would decrease the MBTF, because adding more increases the bigger chance of it failing. The more strain on the hard drive depreciates its life.  
**Have you used cloud storage in the past? Do you prefer local or cloud storage of your data? Explain your answer.**  
I personally like local storage, because you can back it up on as many flash drives as you want. With the cloud, theres always the risk of losing it if you forgot your password, or the servers fail.