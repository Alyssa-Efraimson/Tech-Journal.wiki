## Basic Input/Output System (BIOS)
Program a CPU uses to start the system when its first powered on
This is an older version that supports 32bit processors and motherboards
stored on firmware. in flash memory on motherboard

## Unified Extensible Firmware Interface (UEFI)
Newer version of BIOS that supports 64bit
provides graphical user interface
supports larger storage
faster than BIOS
larger size ROM/ more tools to use

Bios is stored in ROM (Read-only memory) - a type of chip embedded in motherboard and can be upgraded through flashing

# Boot Options

Power on self test (POST) - first test to make sure everything is functional

CMOS Stores setting, can be changed in the bios config menu (usually booted w/ F2 or DEL key)

Best practice is to disable booting from Optical or USB drives to prevent system takeovers - should boot from hard drive

# BIOS/UEFI Security
Password Types: 
Supervisor/admin/setup- requires a pass for opening BIOS config (can still access OS)
User/System - used to lock access from entire computer (usually on one computer)
Storage/hard Drive - locks hard drive from loading OS

Secure boot- verifies that system is secure

# TPM & HSM

Hardware root of trust is the foundation of all secure operations

Hardware RoT- cryptographic module embedded in computer system that endorses trusted exe and attests to boot setting and metrics
scans files/OS

Trusted Platform Module (TPM)- spec for hardware based storage of digital certs, keys, password hashes and other user info

Each TPM microprocesor is hard coded with unique key (endorsement key) that prevents system from being tampered with

TPM can be mananged in UEFI and sometimes OS

Hardware Security Module (HSM) - appliance for generating and storing cryptographic keys that are less susceptible to tampering and insider threats



