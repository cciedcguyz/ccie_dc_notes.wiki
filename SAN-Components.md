**Components of SAN:**
* Storage Arrays
* SAN Switches & Directors
* I/O Connections

**Storage Array:**

* Each Storage Array consists of 1 or more HDD/SSD, JBOD/RAID Controllers, I/O Connections (HBA's)

**SAN Switches:**

* Low end TOR FC switches are called as SAN switches. Example Cat 5K.

**SAN Directors:**

* High end FC switches similar to LAN switches like cat 6k/ n7k which has supervisors / line card modules are called Directors. Example MDS.

**I/O Connections:**

HBA and NICS are the I/O connections.

There are 3 types of HBAs:

* FC HBA. (FC SAN)
* iSCSI HBA (iSCSI)
* Converged Network Adapters (FCOE)

**Question:**

For iSCSI can we use traditional NICs since we are going to encapsulate the SCSI commands in TCP/IP network? If yes then why do we have a iSCSI HBA? Why would you need a iSCSI HBA?