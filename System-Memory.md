## Random Access Memory (RAM)
Used to load applications and files into a non-persistent, fast storage area
(Cheap and fast way to improve performance!)

For offices - 16GB RAM

For Gaming/Server - 32/64GB RAM

Cache - Hi speed memory (small space but fast!)

Storage - Mass storage devices that hold more data but are slower than Cache

Disk Cache - Pulls files from disc into memory and replaces old file

RAM is electronic and very fast vs Hard drives are slow and physical

## Addressing memory 
Processor reaching the files inside the RAM (all data has a diff address inside ram)

Data Pathway - To send and receive info

Address Pathway - To determine where the data is located

Memory -> Memory Controller -(Bus)-> CPU

32bit (x86) - 4 Billion address locations (MAX! 4GB of Data) 
64bit (x64) - 184 quintillion (16EB of Data / More than 4GB!)

## Memory Modules

Single Bank - any module in any slot (modern)

Paired bank - requires paired banks

Larger motherboards have more memory slots etc.

Dual Data Rate (DDR) - most common type of memory used in most systems

Throughput - Calculated based on the bus speed and the width of the data bus

Dynamic RAM (DRAM) - Oldest type of MEM that require frequent Refresh

Static RAM (SRAM) - Solved constant refresh but SUPER EXPENSIVE

Synchronous RAM (SDRAM) - First MEM Module that operates at same speed as motherboard bus

Double Data Rate Synchronous Dynamic RAM (DDRSDRAM) - Doubles transfer speed of SRAM Module (184-pin connector)

DDR2 - Higher latency and faster access to external bus (240-pin connector)

DDR3 - lower volt and higher speed (240 keyed pin connector) 
- throughput is 6.4 to 17 GB/s with max module size of 8GB per mem module

DDR4 -  12.8 - 25.6 GB/s throughput, 32GB per module

DDR5 - 38.4 - 51.2 throughput, 128GB module size

### Size of modules

Small outline dual in-line Memory Module (SODIMM) - Classified as DDR3,4,5. 

## Multi-channel Memory
uses 2 diff memory modules to increase performance and throughput

Single chan mem - 64-bit data bus

Dual chan mem - 128-bit data bus

interleaving gives increased performance. its like using 2 horses on a cart. 

goes up to quad channel, but check your motherboard manual to see what it supports.

Should use same model, speed and throughput!

## ECC Memory

Non-Parity Memory - Standard memory, doesnt check for errors (most common and cheap)

Parity Memory - Basic checking to ensure memory contents are reliable (more expensive and slower, but more reliable)

Mem that has Parity check is going to do basic calcs based on what its seeing - verifies if its good, if not itll throw an error.
Every byte has an associated parity bit.
Wont be able to detect if 2 bits are changed

odd number added up - 1 Parity Bit

Even Number - 0 Parity Bit

90% of errors are single bit. BUT thats not good enough for high stakes application.

Error Correcting Code (ECC) - memory that takes parity up a notch by detecting AND correcting errors

uses Buffered/registered mem - additional hardware (register) between mem and CPU
systems require buffering or registering data to reduce electrical load
to use, the motherboard and CPU must support it.
all modules have to be ECC or not, it will cause errors.

## Virtual Memory/Page File
Block of space on Hard Drive that is allocated by the OS and pretends to be RAM

Page file - Windows

Swap Space - Linux/MAC

They're the same thing - a hidden file on a storage device that pretends to be sys memory




