A PCB that contains principal components of a computer. Central comms backbone - used by all other components to transfer data.

Input - Process of accepting data in a form the computer can use (using a keyboard or mouse)

Output - Process of showing a user the data/info in a form that users can USE (visuals, audio, etc.)

Processing - When the CPU receives info and takes action (asking a multiplication question)

Storage - Process of saving digital data temp or perm.

Motherboards speed is MHz or GHz - speed is measured but multiplication factor of the main bus speed. Volatile storage speed is measured in GHz, Perm is measured in MHz.

# Form Factors
(shape, layout, # of adapter cards - every part should be based on the Motherboard)

Advanced Technology eXtended (ATX) - Full-size motherboard and measures 12" x 9.6"

microATX (mATX) - measures 9.6" squared. has all the same characteristics as ATX EXCEPT it only has 4 expansion cards. 

Information Technology eXtended (ITX) - Mini ITX - Measures 6.7" x 6.7" with only ONE expansion slot.

# CPU Sockets

2 Major Manufacturers - Intel and AMD
(have different socket types)

Zero Insertion Force (ZIF) - allows to install CPU w/o having to push down on it. PINS ARE VERY FRAGILE.

Intel uses Land Grid Array (LGA), pins are on the motherboard not the CPU

AMD uses a Pin Grid Array (PGA), pins are on the CPU. 

Phones, tablets and laptops usually have CPUs Soldered in and cant be removed.

# CPU Features

Simultaneous Multithreading (SMT) or Hyper-Threading

Threading - Single stream of instructions sent by software application to a processor

Multithreading - the ability to do all of the instructions at the same time or in any order. reduces idle time. Increases computers capability. 

Symmetric Multiprocessing (SMP) - Trad workstation and servers have multiple processors. not very useful since most OS dont allow multiple processors. 

Manufacturers started making multi-core processors. 

Virtualization - being able to emulate hardware that isnt really there (VT or AMD-T). 

Extended Page Table (EPT, Intel)

Rapid Virtualization Indexing (RVI, AMD)

Both of these are SLAT Second level address translation features - more power.

# Processor Architecture

x86 (IA-32)
Developed by intel w. 8,16 and 32-bit instruction set
CAN ONLY SUPPORT MAX OF 4GB of RAM

x64
supports 64-bit instruction set

-32-bit systems can ONLY run 32-bit programs

-64-bit systems can run 64-bit AND 32-bit programs

Advanced RISC Machine (ARM)
- used for low power devices
- ex. M1, M1 Pro
- extended battery life
- produces less heat
- uses code to do tasks

devices that are not windows based tend to use ARM.

# Expansion Cards

5 diff types (but only 2 are seen in modern PCS)

PCI - first 32-bit expansion card
- old tech
- maximum bus speed of 33 MHz or 133 MBps

PCI-X - 64-bit expansion card (133 MHz)
-PCI-X 2 has a 266MHz bus
- mostly used for networking and audio cards but NOT graphic, thats why Accelerated Graphics Ports (AGP) were created.

PCIe (Peripheral Component Interconnect Express)  - REPLACES PCI, PCI-X and AGP
- each component plugged in get data directly to the motherboard w/o having to share with other ports
- has x1, x4, x8 and x16 busses
- x1 is common for modems, network, wireless, i/o and audio
- x16 is for graphics cards
- determined by motherboard form factor
- all slots provide 25 watts of power, but the dedicated Graphics slot provides up to 75 watts

Mini-PCIe
- standard PCIe w/ smaller form factor
- found inside laptops, for wireless networking

# 7 Motherboard Installation steps
1. Review Documentation
2. Place motherboard so port cluster is on rear of case
3. insert standoffs that match hole in motherboard
4. Install processors and memory modules b4 installing motherboards
5. recheck alignment and standoff positions
6. secure standoffs using appropriate screw type (do not overtighten)
7. Install power supply and other add-ons to finish build

# Expansion Card Types

Video Card (graphic adaptors) - gives quality signal for monitors
- high speed memory

Video Capture Card - Takes vid signals and processes them

Sound/Audio Card - Gives better output thru audio

Network Interface Card (NIC) - gives you additional network capabilities. Like adding fiber connection, wireless networking etc. 

Riser Card - Special card that goes into dedicated slot, allows you to make cards go horizontally instead of vertically due to space restrictions. 

