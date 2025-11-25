Used to run multiple OS on one computer. 

Host computer that' installed w/ a hypervisor that can be used to install & manage multiple guest OS or VMs

## Hypervisor
Used to manage the distribution of the physical resources of a server or host to VMs
type 1 (bare bones/bare metal) - runs directly on host hardware - faster more efficient
type 2 (Operating system) - run within normal OS 

## Terminal Services
Server-based virtualization solution that runs the application on servers in a centralized location and the users access thru a remote client

## Application Streaming
client-based virt. that allows an application to be packaged up and streamed to users PC

# Containerization 
type of virt. thats more focused on servers. No hypervisor. almost exclusive on linux
Applied by a hostoperating system to provision an isolated execution env. for an application
uses a lot less storage space and processing power.
containers have no way to comm by default
the biggest vulnerability is that if a hacker can get to the host OS, then all containers are compromised

# purpose of VMs
allows higher availability by spinning up vms when needed
essential for cloud computing

## Hyperconverged Infrastructure
allows full integration of storage, network and servers w/o hardware changes. relies on software and Virtualization

## Sandbox
isolated env. to analyze malware etc.

# Resource Req.

Some software does not require CPU to have Virt support. but if its not supported/enabled it will cause performance issues - can be enabled in UEFI/BIOS

Second Level Address Translation (SLAT):
CPU feature -Improves performance of virtual memory when running multiple VMs on a single physical host.

Intel Calls it - Extended Page Table (EPT)

AMD Calls it - Rapid Virtualization Indexing (RVI)

Barebones Windows installation takes 20-50 gigs of space, but you should have more for the applications, files etc,

Linxu takes 4-8 gigs

Mac takes 20-40 gigs

# Security Req.

## VM Escapes
type of attack where a threat actor escapes an isolated VM to send commands to the hypervisor
Very difficult
attacker has to interface with physical resources
easier on a type 2 hypervisor

## VM Hopping
attack where threat actor hops from one VM to another
focused on moving to another VM

## Sandbox Escape
attacker circumvents sandbox to access protected OS

## Concerns
migration over unencrypted network can be exposed
should be encrypted

Data remanence 

## VM Sprawl
uncontrolled deployment of 1 or more VMs
if an attacker can access a sprawled VM, it can be a pivot point for an attack.




