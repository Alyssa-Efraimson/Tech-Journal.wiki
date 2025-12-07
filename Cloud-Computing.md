practice of using a network of remote servers hosted on the internet

# Key Characteristics

## Shared Resources vs Dedicated Resources

### Shared Resources: Arrangement where multiple customers use the same underlying physical infrastructure
- carefully isolated so they cant be accessed by others
- like living in an apartment, you have your own space but you share common things with others

### Dedicated Resources: resources reserved for a single customer
- more expensive, but much more secure and better performance
- like living in a single home

### Metered Utilization
- critical component of how services are priced
- Pricing based on time
- allows business to manage costs 

# Ingress vs Egress

### Ingress : amount of data entering the cloud
- most providers dont charge for ingress, companies want you to!

### Egress : Data leaving the cloud
- this is more costly
- vary by provider
- must be carefully aware of egress charges, essential to review pricing models, monitors data transfers

## Elasticity: allows resources to scale up or down based on demand
- cloud providers can allocate additional resources for extra demand, then can be contracted when demand is lower to save money
- without elasticity you would need to buy the highest hardware to provide for the one/two days a year youd need it! 

## Cloud Availability : ability to access data and apps whenever you need them
Redundancy : Data is replicated across multiple servers
Geographic distribution : ensure services remain operational even if an entire region experiences outage

## File sync : allows users to keep files updated across multiple devices at any time
(google drive, one drive, dropbox)
- valuable for team collab
- relies on steady internet usage

## Multitenancy :
multiple customers can use the same physical infrastructure while keeping their data and apps separate

# Types of Cloud Deployment Models

## Public clouds
Most common, makes resources available over internet
(google, AWS, etc)
inexpensive and quick

## Private Cloud
When a company creates their own cloud environment
ex. GovCloud (US GOV)
a private cloud is used when security is extremely imporatant

## Hybrid Cloud
Can utilize both private and public resources
needs strict rules to ensure security

## Community Cloud
Resources are shared among mult. orgs that have a common service need

# Cloud Service Models

## SaaS
allows end users to access emails/docs/data within web browser, closer to end user
(google docs, turbotax etc.)

## PaaS
Gives user the benefits of using the cloud and the ability to customize their own development to meet unique business needs. Vendor provides hardware but not the software
-includes all the middleware (apache webserver, databases etc.)

## iaaS
a means of provisioning IT resources when needed. gives you every physical/hardware thing you need.
benefits of dynamic allocations (elasticity) without needing to buy the whole package
focused on hardware ONLY, but most providers make you select an OS

# Virtual Desktop Infrastructure
Can host desktop OS within a virtualized env. hosted by a central server
- the server performs all the application processing as well as the data storage
- many companies are offloading to VDI, they don't have to worry about anything b/c a 3rd party will do it
- VDI limits users' local processing capabilities. if there's an outage, everyone is DOWN

## 3 Models

### Centralized Model: Hosts all the desktop instances on a single server or server farm

### Hosted Model: Desktops are maintained by server provider (Daas)

### Remote Virtual Desktop Model: Involves copying the desktop image to a local machine prior to being used by an end user

# Cloud Storage Services

## Cloud Storage Applications
(dropbox, one drive, etc) gives you space on a cloud based server. free or paid depending on your needs

## File Synchronization
ability to sync files from diff devices and send data to and from said devices

## Content delivery Network (CDN)
diff servers all over the world, that locate the nearest server to minimize delay or download time


