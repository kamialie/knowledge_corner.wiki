# Networking

# Contents

+ [Learning resources](#learning-resources)
+ [Certification](#certification)
+ [Standards](#standards)
+ [VLAN](#vlan)
+ [Tools](#tools)


# Learning resources

+ [Introduction to networking](https://www.youtube.com/watch?v=cNwEVYkx2Kk&list=PLDQaRcbiSnqF5U8ffMgZzS7fq1rHUI3Q8)

# Certification

+ [CompTIA Network+](https://www.comptia.org/certifications/network)

# Standards

IEEE - professional association, which amoing other things created many standards for many technologies

+ 802 - LAN technologies
+ 802.3 - Ethernet
+ 802.11 - WiFi

## Cables

UTP cables:
+ straigh through - connecting device to a switch (other end reverses logic for transmitting and receiving)
+ crossover - (old way) connecting switch to a switch or device to device

Auto-MDIX detects the cable type, and adapts if needed

Operation modes:
+ full duplex (send and receive at the same time)
+ half duplex (one at a time)

Thus, two types of fiber cabling - single and dual cores.

## Internet models

OSI stack:
+ [Application](https://www.techopedia.com/definition/6006/application-layer)
+ [Presentation](https://www.techopedia.com/definition/8955/presentation-layer)
+ [Session](https://osi-model.com/session-layer/)
+ [Transport](https://www.techopedia.com/definition/9760/transport-layer) - data
is divided into segments or datagrams
+ Network - adding source and destination addresses forms a packet
+ [Data link](https://www.juniper.net/documentation/software/jseries/junos93/jseries-config-guide-basic/data-link-layer-overview.html) - 
logical connection, MAC addresses, Ethernet protocol; frame
+ Physical

TCP/IP (original, RFC 1122):
+ Application
+ Transport
+ Internet
+ Link

TCP/IP (current):
+ Application
+ Transport
+ Network
+ Data link
+ Physical

## IP addressing

IPv4 classes:
+ A - first bit always 1, 3 octets for hosts
+ B - first two bits always 11, 2 octets for hosts
+ C - first three bit always 100, 1 octets for hosts
+ D - special purpose
+ E - special purpose

CIDR (Classless Inter Domain Routing) - using masks to determine host and network parts

VLSM (Variable Length Subnet Mask)

Broadcast address - all host bits are set (last address); special case
255.255.255.255 when host doesn't know it's ip address yet; routers do not
forward broadcast, but they do forward multicast

Network address - all host bits are not set (first address)

RFC 1918 - private addresses

## TCP/UDP

TCP (RFC 793)

3-way handshake initialization:
+ port numbers
+ ISN (initial sequence number) - random for security purposes
+ window size - how many bytes, thus, segments can send before acknowledging

Window size can adapt to network performance - less dropped segments, bigger
window can be set for the next acknowledgement, and vice versa. Receiver could
also set window size to zero to indicate sender that it is overwhelmed,
effectively making a pause.

UDP (RFC 768)

5 tuple (unique info on connection)
+ local ip
+ local port
+ remote ip
+ remote port
+ protocol

## Ethernet

48 bits long MAC address:
+ first 24 - Organization Unique Identifier (OUI) is assigned by IEEE
+ second 24 - vendor assigned

`ffff.ffff.ffff.ffff` - broadcast address

There are many multicast addresses (look up)

Carrier Sense Multiple Access (CSMA)
+ Collision Avoidance (CSMA/CA) - try to determine when network is idle, then
send the packet
+ Collision Detection (CSMA/CD) - when collision is detected, device waits
random amount of time for another attempt

Bridge functions:
+ flooding
+ learning
+ forwarding
+ filtering
+ aging

Switch operation modes (determined by manufacturer):
+ store and forward - get the full frame, then forward
+ cut through - wait enough to get the destination address, then forward
immediately (no error checking performed)
+ fragment free - get and check first 64 bits, if not error, forward everything
immediately

[CAM table](https://networkengineering.stackexchange.com/questions/43736/why-is-the-cam-table-in-a-switch-called-cam-table-and-not-mac-table-even-though)

### VLAN

Layer 2 technology, but other layers communicate with it, like layer 3.
Typically one subnet per VLAN.

Each VLAN has an 12 bit ID (first and last one are reserved).


# Tools

## netstat

+ `netstat -ano` - list connections owned by processes, protocol used and
connection status
