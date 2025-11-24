# Hard Disk Drive (HDD)
Device that stores data on a metal or glass platter coated w/ magnetic substance
- divided into tracks and sectors.
- each sector has a width of ~ 512 bytes, each track varies based on drive geo. set during formatting
- comes in different RPM (5400-15000, slow to fast). the faster the HDD the faster performance.
- HDDs are much cheaper, but slower than SDDs
- Connected with SATA (7+15)
- Legacy systems use a ribbon cable with molex (IDE/PATA)



## Sizes of Hard Drives
2.5 inch + 3.5 inch: normally reserved for internal hard disk drives and solid state devices
5.25 inch: Reserved for optical drives, tape backup + floppy disk

### Buffer Size
internal buffer or cache on HDD that allows drive to cache a lot of the data.
- typical buffer size is 8-255 megabytes 

### Serial Attached SCSI (SAS)
point2point serial protocol that is used to move data to and from a HDD in high end env.
-comes in 4 varieties (slow to fast)
-allows backwards compatibility

# Solid State Drives (SDD)
Use flash memory to implement persistent mass storage instead of using rotating platters
- better performance (almost instant) but more expensive
- less likely to damage or lose data
- small form factor

### SSD Form Factors

### 2.5" SSD
used when replacing a trad hard drive inside a laptop or smaller desktop

### 1.8"

### M.2
Small and great for laptops
rely on SATA

### mSATA 
smaller form factor that allows SSD to be packaged as an adapter card that can be plugged into a combo data and pwr port on MotherBoard


### Non-Volatile Memory Express (NVMe)
used w/ m.2 factor SATA devices, allows plugging directly into motherboard using the NVMe port

# RAID (Redundant Array of Independent Disks)
allows you to combine multiple physical hard disks into a single logical HDD inside the OS

## RAID 0 (Striping)
Two drives that displays as one drive
data is split across the two disks
- great for speed but NO redundancy (if one fails you basically lose all the data)
- No loss of space on disks

## RAID 1 (Mirror and Redundancy)
Mirrored disk array
everything put on Disc 0 is also put on 1
- full redundancy
- loss of space on one disk

## RAID 5 (Redundancy thru Parity)
Not a full copy of everything, uses 3 disks minimum
The drive used for Parity cannot be used as space
Most common Raid, heavily used in server envs
- can lose one disc and keep operating bc the data can be calculated by the chunks stored in other disks

## RAID 6 (5+1)
same as RAID 5 but with DOUBLE Parity
can lose 2 disks and keep operatin'
- better redundancy

## RAID 10 (mirror + stripping)
Two RAID 1's placed in a RAID 0 config
takes up 4 disks but only loses half disk space
-good speed and redundancy

RAID can be can be categorized bt
-Failure Resistant: RAID1/5 protects against loss of array data if a single disk fails
-Fault Tolerant: RAID1/5/6 if a single component fails
-Disaster Tolerant: has two independent zones with full access to data (can lose either half but it still functions) RAID10

### Removable Storage
Any storage device that can be moved w/o having to remove it from the inside of the case

Flash drives, memory cards, tape drives, floppy

## hot-swappable
capable of being removed w/o disrupting the power (USB, thunderbolt, eSATA)

SATA Supports hot swapping but only if you enable AHCI  (Advanced Host Controller Interface) usually not enabled by default

# Memory Cards
SD
MiniSD
MicroSD
CompactFlash
MemoryStick

in order to write and read, you need a memory card reader!

## Tape Drives
Uses magnetic tape and is placed in a reader. Basically legacy cloud. backups stored to tapes, then can be easily shipped to other facilities.
Standard taped = 140GB
LTO Ultrium Tape = 3TB data

# Optical Drives
CD/DVD/Blu-ray

CDs are the oldest and dont hold much data (650-700MB). uses lasers to burn data onto and read. Long Wavelength

DVDs can hold up to 4.7 - 8.4GBs - red laser light to read. med wavelength

Bluray uses blue lazer - holds 25-50GB of data. uses short wavelength

Come in 3 types 

ROM, write once, Write many or erasable.

Optical drive speed in called an X-rating:
CDs:
1X for music, pretty slow/ 150KBs
2X/4X/16X/24X for Data. multiply number by that 150KBs to get value
DVDs:
1X = 1.385 MBs
Bluray:
1X = 4.5MBs (typical speed is 8X)

Optical drives need an open bay, connected by SATA or you can use portable readers with USB.





