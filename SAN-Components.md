**Components of SAN:**
* Storage Arrays
* SAN Switches & Directors
* I/O Connections

**1. Storage Array:**

* Each Storage Array consists of 1 or more HDD/SSD, JBOD/RAID Controllers, I/O Connections (HBA's)

**2.1 SAN Switches:**

* Low end TOR FC switches are called as SAN switches. Example Cat 5K.

**2.2 SAN Directors:**

* High end FC switches similar to LAN switches like cat 6k/ n7k which has supervisors / line card modules are called Directors. Example MDS.

**3. I/O Connections:**

HBA and NICS are the I/O connections.

**3.1 HBA:**

* Host BUS Adapters.
* Analogous to NIC in Ethernet LANs.
* EACH HBA has a World Wide Name (WWN) which uniquely identifies the HBA.
* Each port in a HBA will have a World Wide Port Name (WWPN) which identifies a port uniquely within a HBA.
* WWN and WWPN are 8 bytes in length and are burnt-in addresses.
* More about the HBA addressing in the FC page.

There are 3 types of HBAs:

* FC HBA. (FC SAN)
* iSCSI HBA (iSCSI)
* Converged Network Adapters (FCOE)

**Question:**

For iSCSI can we use traditional NICs since we are going to encapsulate the SCSI commands in TCP/IP network? If yes then why do we have a iSCSI HBA? Why would you need a iSCSI HBA?