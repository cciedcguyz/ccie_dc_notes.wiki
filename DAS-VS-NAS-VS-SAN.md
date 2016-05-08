There are different ways of connecting hard drives to your Server. Based on how it is connected there are three concepts in storage.


**DAS: Direct Attached Storage**

When your Hard disk is internal or its an External Hard disk connected via a USB/Firewire interface then its called Direct Attached Storage. The main definition is that you cannot share this disk drive with other systems. Only 1 system can use this resource.

**NAS: Network Attached Storage**

As the name suggests its a Storage that is attached to a Network. Similar to Network Printer. All the systems connected to the network can share this storage. There are restrictions with NAS. This is used only as an external File Server. The most common use of NAS is the Linux /home folder mounts.

We generally login to the Linux Servers that are given to us in the organisation to access the lab/work related tasks. There will be multiple servers given to us and we can login to any of the servers whichever is NOT heavily loaded. No matter which ever server you login your /home folder's content us going to be the same. How is this possible. They will have a file server/filer which will host this folder. This folder is shared across the network using File service protocols such as NFS and are mounted into each of the linux servers.

Remember NAS uses File Level Protocols only. File level protocols include NFS/CIFS. Block level protocols are NOT supported in NAS.

**SAN: Storage Area Network**

Storage Area Networks are completely different beast altogether. If you want to externalize storage and you want to share the storage across the network then go for SAN. SAN supports more than just file sharing services. It supports Block Storage. This means we can boot from the External Storage and also install say for example any application on the externalized storage. SAN uses Block Storage Protocols ONLY. SCSI, iSCSI, FC FCOE are examples of Block Level Protocols.


**SAN Types:**

* IP SAN - Slow and Lossy, Cheap, Poor Man's SAN. Example: iSCSI
* FC SAN - Fast and Non-Lossy, Uber Expensive. Example: FC, FCOE,FCIP.

**Question:**

* As a Storage Admin when will you recommend DAS?
* I want to install OS from the network what type of Storage to use?