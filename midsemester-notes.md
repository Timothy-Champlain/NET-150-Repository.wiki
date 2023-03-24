Bus Topology is simple, uses less cable, uses coaxial cable, not very secure (everyone can view everyone’s data), electrically annoying (requires a termination at each end), a break in the cable will take out the entire network, only one device can talk at a time

Ring Topology is predictable, everyone gets their turn, no collisions, predictable, often many devices are inactive so inefficient with “bursty nets”, if a system removes itself from the network, there can be problems

Mesh Topology is very interconnected, lots of redundant paths, fault tolerant, complicated cabling, expensive, doesn’t scale up well

Star Topology (common with modern LAN) all devices are connected to one central device, single point of failure, but if a cable is cut, only one node goes down

Star-Mesh Hybrid Topology balances efficiency and redundancy, star connects user devices but backbone networks are meshed, enterprise networks

Physical/MAC Address = 12 digit hex number, acts as the post address of a device, tied to the NIC, unique to each device

OSI (7-1):
-Application = end user software stuff like HTTP
-Presentation = encodes and encrypts data between 2 devices
-Session = creates communication channels between devices, sets checkpoints during data transfer
-Transport = takes data transferred in the session layer and breaks it into “segments” on the transmitting end, reassembled the segments on the receiving end, turning it back into data that can be used by the session layer, carries out flow control, sending data at a rate that matches the connection speed of the receiving device, and error control, checking if data was received incorrectly and if not, requesting it again.
-Network = breaks segments into packets and reassembles packets on the receiving end, also routes packets across a physical network, uses IP addresses
-Data link = establishes and terminates a connection between two physically-connected nodes on a network, breaks up packets into frames and sends them from source to destination. Composed of Logical Link Control (identifies network protocols, performs error checking and synchronizes frames) and Media Access Control (uses MAC addresses to connect devices and define permissions to transmit and receive data).
-Physical = responsible for the physical cable or wireless connection between network nodes, defines the connector, the electrical cable or wireless technology connecting the devices, and is responsible for transmission of the raw data

A router connects 2 or more networks or subnets 

A network hub is a node which broadcasts to all devices connected to it
A network switch send packets directly to devices

A broadcast domain is a collection of network devices that receive broadcast traffic from each other
The broadcast address is a multipoint connection in IP networks that automatically reaches all nodes in the network without knowing the recipient addresses
A default gateway is the IP address which sends traffic to other networks or subnets

IPv4 is a 32 bit number which identifies a network interface on a machine. Think of it like a license plate, while the MAC Address is the Vehicle Registration Information. 
Private IP addresses, can’t route to these on the internet:
192.168
172.16 up to 31
Starts with 10

A subnet mask divides the IP address into 2 parts: the host and the network. Allows them to be many more IP addresses.
![image](https://user-images.githubusercontent.com/115021814/224192098-b575e836-091c-48ee-a616-ecf253c8423b.png)

ICMP and ARP in wireshark

You can do this

Switch is point to point
Hub is broadcasts to all nodes