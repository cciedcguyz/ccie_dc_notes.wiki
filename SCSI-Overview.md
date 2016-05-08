* SCSI stands for Small Computer Systems Interface

* SCSI was developed initially to enable faster and more efficient communication between the processor of a PC and the peripheral devices attached to it.

* Peripheral devices include printers, scanners, hard drives, CD drives etc.

* Gradually SCSI evolved and became a popular storage protocol that enables successful communication between storage devices.

* Its a client/server architecture.

**SCSI Jargons:**

Note: Here I/O does NOT refer to HBA or NIC

* Any individual I/O device is referred to as a Logical Unit (LU).
* Each LU is associated with a unique address called Logical Unit Number (LUN)
* Any LU that starts a service request is called an INITIATOR.
* Any LU or a set of LU towards which a service request is targeted is called as a TARGET.
* A Service request is popularly known as a SCSI task or a SCSI command
* SCSI uses Block I/O technology.
* When server requests a data from a storage device in SAN the storage device in retrieves the required data and formats the data into blocks. 
* Each SCSI block indicates the location and address of the LU from which it was retrieved.
* The blocks are then placed on a SCSI (Internal HDD) or FC (SAN Storage) link to be sent to the initiator.
* On receiving these blocks the initiator formats the blocks into corresponding packets of the native network protocol such as TCP/IP so that these packets are successfully transmitted to network clients.
Note: Servers are Initiators and Storage Arrays are Targets in SAN.

You can find more details about the SCSI command format in this link.

https://en.wikipedia.org/wiki/SCSI_CDB

