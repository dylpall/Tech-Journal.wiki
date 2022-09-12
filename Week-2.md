### Homework Verification
![image](https://user-images.githubusercontent.com/112408682/189151088-3d5c463d-0e9a-4f3c-91b3-efe309d1c133.png)

# Week 2 Journal
## Processor Overview
The heart of every computer is what's called a processor, or CPU for short. The processor is a special chip inside the motherboard that determines the instructions, inputs & outputs, and calculations for the computer.
## Processor Basics
All processors are measured in gigahertz, but they come in a variety of different speeds.
* 1 hertz = 1 cycle per second
* 1 gigahertz = 1 billion cycles per second  
The original processor, the 8088 microprocessor, ran around 4.77MHz. The processors nowadays run around 5GHz. The amount of bits processed is the register size. The first processors register size is 16 bits, or 2 bytes. The CPU's nowadays have register sizes as much as 64 and 128 bits.  
All processors operate on 1's and 0's. Electronic lines called a 'bus' are used to move the 1's and 0's around.  
**Clock** - the speed of the processor's internal clock, measured in gigahertz  
**Bus Speed** - the speed at which data is delivered when a particular bus on the motherboard is being used  
**FSB** - front side bus, speed between CPU and some motherboard components  
**BSB** - back side bus, the speed between the CPU and the L2 cache located outside the main CPU but on the same chip  
**PCI bus speed** - the speed at which data is delivered when the PCI bus is being used  
**PCIe bus speed** - the speed at which data is delivered when the PCIe bus is being used  
**AGP bus speed** - the speed at which data is delivered when the AGP bus is being used  
**CPU speed** - the speed at which the CPU operates, can be changed on some motherboards  
**CPU throttling** - reducing the clock frequency to slow the CPU in order to reduce power consumption and heat  
  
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

Buses
Allows computer components to communicate
Only one system can use the bus at a time
Synchronous vs. Asynchronous
Point-to-point vs. Multipoint
Require protocols

Clocks
Synchronizes the actions of a system
Most systems have a master clock to govern everything
Many hardware actions happen only on clock ticks
Shorter clock cycles mean faster performance
But they must allow time for actions to happen
Overclocking is dangerous
Registers
High-speed storage within the processor
Temporarily hold data as instructions are decoded and executed
General Purpose vs. Special Registers
Ex. Program Counter
Caches
Memory that stores frequently accessed data
Several layers
L1: part of the processor
L2: near (but not on) processor
L3: farther away than L2, maybe on motherboard
Main memory
Holds both program instructions and data
Volatile - erased when the computer is turned off
