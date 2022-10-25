## I/O Interface
The CPU is an interface with special communication links by the peripherals connected to any computer system. There is special hardware parts between CPU and peripherals to supervise and synchronize the input and output transfers that are called interface units.  

The information that is transferred between the CPU to the external device is originally from the memory unit. CPU is just a process to transform the information except the source and target is primarily the memory unit. Data transfers between CPU and the I/O devices may be done in different modes.  
3 Possible ways:
1. Programmed I/O
2. Interrupt - initiated I/O
3. Direct memory access(DMA)

### Programmed I/O
The results of the I/O instructions that are written inside the computer program. Each data transferred is started by the instruction in the program, typically transferring from the CPU register and memory.  
Ex) The I/O device does not directly access the memory unit.

### Interrupt - initiated I/O
