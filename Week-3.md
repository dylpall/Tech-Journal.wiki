### How to Access The Online Textbook:  
1. Go to [Champlain Library](https://login.cobalt.champlain.edu/login?qurl=https://learning.oreilly.com%2flibrary%2fview%2fcomptia-a-complete%2f9781119862918%2f)  
2. Login  
3. Search for "Complete CompTIA A+ Guide to IT Hardware and Software, Seventh Edition"  
4. Click on the first book.
5. Scroll to the bottom and click "**Online Access**"
6. When asked to login, select _Institution not listed?_  
7. If you have not created an account, create one with your school email. If you've created an account, login.  
8. You should have access to the textbook now.  

# Memory
The two main types of memory are random-access memory (RAM) and read-only memory (ROM). RAM is divided into two major types: dynamic RAM (DRAM) and static RAM (SRAM). The operating system's memory management modules are in charge of monitoring the locations of free and allocated memory and making memory accessible to new processes. DRAM is cheaper but slower than SRAM. Using DRAM, the 1s and 0s inside the chip must be refreshed. Over time, the charge, representing information inside a DRAM chip, leaks out. The information, stored in 1s and 0s is periodically rewritten to the memory chip through the refresh process.  

### Memory Modules
- DDR - 184 pins
- DDR2 - 240 pins
- DDR3 - 240 pins
- DDR4 - 288 pins
<img width="664" alt="Screen Shot 2022-09-19 at 11 22 52 PM" src="https://user-images.githubusercontent.com/112408682/191160463-a657d493-2b0f-4b27-91bb-c3471d37068e.png">

## Monitoring Memory Using Windows
If you do Ctrl + Alt + Delete on windows, it will open up task manager, navigate over to the _Performance_ tab and you will see your GPU, CPU, memory, etc.
<img width="564" alt="Screen Shot 2022-09-19 at 11 28 21 PM" src="https://user-images.githubusercontent.com/112408682/191161022-72b77a71-ec41-4182-8e70-00669b42376d.png">

## Flash Memory
Flash memory is a type of nonvolatile, solid-state memory that holds data even when the computer power is off. PCs use flash memory as a replacement for the BIOS chip. Digital cameras use flash memory to store pictures; scanners use flash memory to store images; printers use flash memory to store fonts. Flash memory does not have to be refreshed like DRAM, and it does not need constant power like SRAM.

## Partitioning  
Memory partitioning is the process of breaking up the memory into different parts. Partitions are what we name these divisions. When using fixed portioning, physical memory is divided into equal or varying-sized partitions to which a process can be assigned. By allowing partition sizes to be modified even after they have been created, variable partitioning addresses the issue of internal fragmentation present in fixed partitioning.  

## Virtual Memory
A computer system method known as virtual memory allows an application program to appear as though it has contiguous working memory (also known as an address space), even though it may really be physically fragmented and even overflow onto disk storage. A swap file is a block of hard drive space that applications use like RAM.

## Paging
In paging, the software is divided into equal-sized pages and the physical memory is divided into page frames of the same size. Since the dimensions of the page frame and the page are the same, any page can be allocated to any available page frame and will precisely fit there.

## Memory Requirements
* Relocation - programs not loaded into a fixed point in memory but may reside in 
various areas.  
* Protection - each process should be protected against unwanted interference by other 
processes either accidentally or intentionally.  
* Sharing – Protection mechanisms must be flexible enough to allow a number of 
processes to access the same area of memory.  
* Contiguous Organization – Programs are normally organized into sequential modules 
some of which are non-modifiable and some of which contain data that may be 
modified.  
* Non-contiguous Organization – Computer memory is organized into varying 
locations based on need vs. available space.  

## Segmentation
Memory segmentation is one of the most common ways to achieve memory protection. In 
a computer system using segmentation, an instruction operand that refers to a memory 
location includes a value that identifies a segment and an offset within that segment.  
***
**Based on the number of applications you typically run and the amount of physical RAM on your system, do you think your personal computer should use a larger or smaller page file?** If I was doing a lot of coding, or had multiple programs open that used a lot of my CPU, then yes I would go with a larger page file. On the other hand, I'm not and only doing the bare minimum so I don't need anything big.  

**Talk about your experience with using flash memory (for example, USB flash drives) in the past. Do you think making hard drives out of flash memory rather than spinning disks would be a good decision?** I use USB flash drives all the time, I keep a ton of important and personal data on some flash drives. I know my dad keeps old pictures on flash drives so they don't take up space on his computer but he has them handy if we want to take a trip down memory lane.
***
# Glossary
Main Hardware Component Categories:  
1. Central Processing Unit (CPU)  
2. Main memory  
3. Secondary storage device  
4. Input/Output Devices  
5. Motherboard  
  
**Central Processing Unit (CPU)**  
CPU - hardware component that runs programs including;  
* Control Unit  
-Retrieves and decodes program instructions  
-Coordinate computer operations
* Datapath  
-Arithmetic logic unit (ALU)  
-Registers  
* Arithmetic Logic Unit (ALU)  
-Arithmetic operations  
+, -, etc  
-Logical Operations  
<, =, etc
* Registers  
-Memory slots in the processor that store data for faster lookup  
-General vs Special  
~ Program Counter (PC) register  

* Buses  
-Allows computer components to communicate  
-Only one system can use the bus at a time  
-Synchronous vs. Asynchronous  
-Point-to-point vs. Multipoint  
-Require protocols  

* Clocks  
-Synchronizes the actions of a system  
-Most systems have a master clock to govern everything  
-Many hardware actions happen only on clock ticks  
-Shorter clock cycles mean faster performance  
~But they must allow time for actions to happen  
~Overclocking is dangerous  

* Registers  
-High-speed storage within the processor  
-Temporarily hold data as instructions are decoded and executed  
-General Purpose vs. Special Registers  
~Ex. Program Counter  

* Caches  
-Memory that stores frequently accessed data  
-Several layers  
~L1: part of the processor  
~L2: near (but not on) processor  
~L3: farther away than L2, maybe on motherboard  

* Main memory  
-Holds both program instructions and data  
-Volatile - erased when the computer is turned off  