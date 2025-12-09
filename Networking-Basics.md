# Networking Hardware

## Network Interface Card (NIC)
provides ethernet connection to the network
- copper, fiber, wireless

## Hub
has a number of diff ports between 4-48, allows that many computers to be connected to the hub
- wired copper connection, rj45
- 10-100mbs/s 
- all computers attached to the hub can't do things at the same time. causes collisions that slow down network
- lack of privacy, its broadcasted to all ports

## Switches
smart hubs, remembers who is on each port.
- increased security, prevents collisions
- unmanaged switch - performs w/o config (good for small networks)
- managed switch - performs function w/ config (better for large networks in need of security)

## Wireless Access Point 
allows wireless devices to connect to a wired network
- allows you to extend wireless connection (wifi)

## Router
used to connect two/more diff networks together, talks to others by their IP address

## Firewall
scans and blocks traffic that enters or leaves network
uses access control points/ "security guard"
- contained in Unified threat management (UTM)

## Patch Panel
allows cable network jacks from a wall into a central area
- much cheaper than switches
- better for if you're constantly unplugging/ changing things

## Power over Ethernet (PoE)
supplies electrical power from a switch port over an ordinary data cable to a power device (cameras, WAPs)
3 types: 
802.3af - oldest version, least power (13W) 
802.3at (PoE+) - allows 25W
802.3bt (PoE++) - up to 51W (type 3) or 73W (type 4)

BUT you need: a switch that supports PoE, proper cabling (cat 6 or above), a power device.

if you dont have a PoE device you can use a Power Injector, from wall outlet

## Cable Modem
translates coax cable signals into radio frequency waves into something that can be used by rest of network

## Digital Subscriber Line (DSL Modem)
Device that translates coax cable signals into phone lines

## Optical Network Terminal (ONT)
terminates fiber connection

## Software Defined Networking (SDN)
Way of virtualizing the network hardware

# Network Types

## Personal Area Network (PAN)
smallest type of wired or wireless network and covers least amount of area (10 feet)
-bluetooth / usb

## Local Area Network (LAN)
connects all components in a limited distance (300Feet)
- smaller distance with Cat cables
- ethernet (IEEE 802.3)
- Wi-fi (IEEE 802.11)

## Metropolitan Area Network (MAN)
connects scattered locations across a city or Metro Area (larger LAN, smaller than WAN ~25 Miles)

## Wide Area Network (WAN)
connects geographically disparate internal networks and consists of leased lines or VPNs (largest WAN is the internet!! But they dont always have to be public)

## WLAN Wireless LAN
a wireless method for two or more devices that creates a LAN using wireless frequencies (wifi)

## SAN (storage area network)
provisions access to configurable pools of storage devices that can be used by app servers
- mostly isolated from other networks

# Internet Of Things
global network of apps and devices that have been equipped w/ sensors, software and network connectivity to report state and config
- managed remotely
- (ex. building/home automation systems, IP video systems, access control systems, scientific/industrial equipment)
- should be on their OWN network. IOTs have a lot of security flaws

## Twisted Pair Cables
Most common cabling tech used in LANS
- typically 8 copper wires twisted into 4 pairs
- more twists, more speed
- CAT 5 - CAT 8

### UTP 
unshielded Twisted Pair - most common

### STP 
Shielded twisted pair - shield has more EMI protection, more expensive, less flexible cable

BOTH have a max length of 300 FEET! terminated with 8pin RJ45 connectors

(RJ = Registered Jack)

## Bandwidth
measures theoretical max amount of data a cable can handle

## Throughput 
the actual amount of data a cable can trasmit IRL

## SPECS

### Ethernet standard:
designation given to a particular category that allows to easily understand the bandwidth and the cable type

Cat 5 (fast ethernet) = 100BASE-TX - 100mbps - 100 meters

Cat 5e (Gigabit Ethernet) = 1000BASE-T - 1000mbps - 100 meters

Cat 6 = 1000BASE-T/10GBASE-T - 100Mbps/10Gbps - 100 meters/55 meters

CAT 6a = 10GBASE-T - 10gbps - 100 meters

CAT 7 = 10GBASE-T - 10gbps - 100 meters

CAT 8 = 40GBASE-T - 40 Gbps - 30 Meters

## Plenum-Rated Cables
designed for use in plenum spaces (areas that facilitate HVAC)
- use fire resistant coatings
- required by building codes
- more expensive

## Non-plenum rated (riser)
used where areas where strict fire codes dont comply
- pretty flammable
- less expensive

## Direct Bury Cables
designed to be installed underground w/o the need for additional conduit or other protective sheathing
- made with heavy duty waterproof material
- more expensive
- need proper trenching / installation


