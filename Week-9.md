## Networking Overview
A network as it relates to computers is two or more devices that have the capability to communicate with one another and share resources. A network allows computer users to share files; communicate via email; browse the Internet; share a printer, modem, or scanner; and access applications and files.  

**PAN** - Personal area network; personal devices such as a keyboard, mouse, TV, cell phone, laptop, desktop, mobile device, and video games small enough that can communicate in close range from wired or wireless networks.  
**LAN** - Local area network; a group of devices that can share resources in a single area like a room, home, or building.  
**MAN** - Metropolitan area network; connectivity between sites within the same city. A MAN connects multiple LANs.  
**WAN** - Wide area network; communications between LANs on a large geographic scale.  
**WLAN** - Wireless LAN; a wireless network that consists of an access point and some wireless devices including laptops, tablets, and smartphones.  
**WWAN** - Wireless WAN; wireless connectivity for a larger geographic area using a mix of technologies such as cellular or WiMAX.  

## Network Topologies
The physical network topology is how the network is wired. The most common type of LAN is ethernet. Each network device connects to a central device, normally a hub or a switch. Both the hub and the switch contain two or more RJ-45 network jacks. When a workstation provides data to a hub, the hub broadcasts the information out all ports other than the one via which the data was initially sent. Collisions might happen when a hub is utilized. A swap would be a better answer. A switch maintains an address table. When a switch receives data, it searches the switch table for the destination MAC address and sends the data out the appropriate port. Collisions are also eliminated via a switch.

## The OSI Model
An industry standard for data transport via networks is the OSI model. The model specifies a number of rules, including (1) how the various transmission media are set up and connected, (2) how network devices that speak different languages interact with one another, (3) how a network device contacts another network device, (4) how and when data is transmitted across the network, (5) how data is sent to the right device, and (6) how it is determined whether the network data was correctly received. A set of rules must be applied to each of these duties, and the OSI model offers a framework for these rules to fit.

## TCP/IP Model
A network protocol is a language used for data transfer. A collection of protocols that are intended to cooperate is known as a protocol suite. The current protocol suite used in networks is called Transmission Control Protocol/Internet Protocol. It is the most widely used network protocol and is necessary for Internet access. TCP/IP is the common protocol used by the majority of businesses.  

## Network Addressing
A MAC address and an IP address are the two types of addresses that are often allocated to network interfaces. Hexadecimal representation of a 48-bit unique number that is burnt into a chip on a NIC is called a MAC address. Every computer on the network has a different MAC address. The initial 24 bits of the MAC address, however, only serve to identify the manufacturer. A Layer 2 address or physical address is another name for the MAC address. The IP address is a much more organized way of addressing a computer and is sometimes known as a Layer 3 address in reference to the OSI network layer.

## IP Addressing
Network number and host number are the two main components of an IP address. The part of an IP address known as the network number designates which network the machine is connected to. The network number is the same across all computers connected to a network. The individual machine on the network is represented by the host address. Otherwise, communication between computers on the same network would not be possible.

## Network Troubleshooting
To troubleshoot a network, one step is to count the number of impacted devices. For instance, if only one computer on a network is unable to communicate, the situation will be handled differently than if multiple machines on the network are unable to do so. If a network port is questionable, test it with a loopback connector or a different connection. Using a straightforward test is the simplest approach to figure out how many devices are having issues. The ping command is a tool that may be used for testing as the majority of computers utilize TCP/IP.

**Ping** - The ping command can be used to check connectivity around the network, you can also suspect no connectivity or intermittent connectivity. The ping command can be used to determine whether the network path is available, if there are delays along the path, and whether the remote network device is reachable. Ping sends a packet to an IP destination that you can determine and then reply is sent back from the destination device if it all works fine.  

***

**How would you classify Champlain's network (for example, is it a PAN, LAN, or WAN)?**  
I would say Champlain's network classifies as a LAN network. The area is small and the network is spread throughout all the buildings.  

**Between the OSI and TCP/IP Model, which one seems more useful for describing networks?**  
The OSI Model is a logical and conceptual model that defines network communication used by systems open to interconnection and communication with other systems. The TCP/IP models on the other hand help you to determine how a specific computer should be connected to the internet and how you can be transmitted between them.  

**Suppose a colleague came to you and said that they could not connect to a website. How might you use some or all of the network tools from this chapter to diagnose the problem?**  
I would suggest running a network troubleshooting. It will give the best solution and will solve any issues.