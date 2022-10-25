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
The CPU is kept busier than necessary. Using an interrupt-driven technique for data transfer can probably prevent this situation. by informing the interface to send an interrupt request signal whenever data is available from any device using the interrupt facility and specific commands.  

The I/O transfer rate is limited by the speed in which the processor can test and service a device.  
The processor is tied up in the the I/O transfer by managing the number of instructions that must be executed for every I/O transfer.

### Direct Memory Access
The data that is transferred is between a fast storage media like a magnetic disk of the memory unit limited by the speed of the CPU. The peripherals are directly communicating with one another by using the memory buses and removing the intervention of the CPU. The technique it uses is otherwise known as directly memory access, or DMA for short.

## Serial and Parallel Transmission
There are only two methods  when transferring data between two computers; Serial and Parallel Transmission  

**Serial Transmission**  
In Serial Transmission, the data-bits flow from one computer to another in bi-direction meaning two direction. During Serial Transmission, 8 bits are transmitted at a time with a start and stop bit.  

**Parallel Transmission**  
In Parallel Transmission, multiple bits flow together from one another. Parallel is faster than serial transmitting bits. Parallel is really only used for transferring a short distance.  

***

**Pick an I/O device (keyboard, scanner, USB thumb drive, etc.). Describe what I/O control method would be best for the device and whether it should use character or block I/O.**  
A printer for example uses programmed I/O because the printer collects data from the computer and it is told to print the outcome of whatever the user chooses.