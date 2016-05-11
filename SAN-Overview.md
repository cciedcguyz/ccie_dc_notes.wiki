**Why SAN?**

For a shared external storage there are only 2 options in the industry. They are

* SAN
* NAS

NAS uses File level Protocols such as NFS/CIFS which means it can only be used to share files.

SAN uses Block level Protocols such as SCSI which means it can be used to write in block levels. This means that if you want to boot from external shared resource or install application in the external storage kind of use cases then go for SAN.

All the disk (Internal or external) reads and writes are done by SCSI commands. In case of SAN also the servers use the SCSI commands. The only difference being the SCSI commands are carried by a transport protocol.

Traditionally SCSI commands were developed thinking that hard drives are going to be internal to the server. As industry grew we had to externalize the hard drives for the reasons that we have already talked about. SCSI though works on the assumption that SCSI reads and writes will never be lost. Because of which there were challenges to make sure even though the SCSI commands are carried in the network they should never be lost.

With this requirement the SAN industry could NOT rely on the traditional Ethernet LAN network technologies as they are Lossy in nature and at that time were NOT high speed. So the industry chose Fiber Channel as their physical medium.

**Why FC?**

* High Speed (4G,8G,16G)
* NOT Lossy

**To know more about why FC was chosen for SAN rather than Ethernet click [here](http://blog.globalknowledge.com/technology/cisco/routing-switching/ethernet-switching-vs-fiber-channel-switching/)**

**Why Ethernet is also being used these days for SAN?**

* The Ethernet Industry was stuck in 1G for a long time and eventually high speed Ethernet matured in the industry and now it supports 10G,40G,100G etc.

* Now with high speed Ethernets and high quality Hardware QOS is NOT a problem so Ethernet can also be tuned to NOT be lossy.

* Because of these reasons Ethernet LAN networks are also becoming popular for SAN.