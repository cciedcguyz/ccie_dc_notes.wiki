When multiple Hard disks are present in a server we can write more efficiently to the hard disks. There are predominantly two architectures present in the industry to manage multiple hard disks.

* RAID Architecture.
* Non RAID Architecture (JBOD).

**RAID Architecture:**

RAID as the name suggests is Redundant Array of Independent Disks. RAID can give you data redundancy in case of a physical hard disk failure. RAID 5 can support 1 hard disk failure simultaneously and RAID 6 can support 2 physical hard disk failures simultaneously. 

A basic tutorial about different RAID levels please refer to this link:

http://www.thegeekstuff.com/2010/08/raid-levels-tutorial/

**There are 2 types of RAID:**

* Software RAID: Done by the OS. Its slow.
* Hardware RAID: Done by the RAID controller. Its fast.

**JBOD Architecture:**

JBOD as the name suggests is "Just a Bunch of Disks" and is a NON-RAID architecture. It does not support any redundancy in case of hard disk failures.

**What to choose between JBOD and RAID?**

It depends on what type of data is being stored and how critical is the data to your business. Refer to this link to choose the type of architecture that you need.

http://www.acnc.com/blog/jbod-vs-raid-cost-effective-network-storage-options/

Since we are from Networking industry we need to understand these **[terms](https://github.com/cciedcguyz/ccie_dc_notes/wiki/Data-Redundancy-VS-Data-Backup-VS-Version-Control)** properly before deep diving into storage



Question?

* I want to go for JBOD for my enterprise network. What are the basic services needed for me to recover in case of disaster. 