

## How does an initiator communicate to a Target:

**Before we get into fabric services we need to understand what are the steps involved for an end-end communication via SAN**

* Fabric Switches are interconnected. When the switches boot up a principal switch election happens.
* Principal switch is elected.
* Each switch is assigned a Domain-ID.
* FSPF is run and each switch knows how to reach and the shortest path to reach the other switch.
* End hosts connect to the Fabric and send a host registration which is also called as FLOGI (Fabric Login).
* The switch which receives the FLOGI requests assigns the FC-ID for that host.
* The end hosts now share the WWPN. This is called as Port login or PLOGI. This gives the WWPN and FC-ID mapping.
* PLOGI messages sent by the host are received by the Fiber channel naming service running on the Switch.
* The FCNS database is built on the switch which is nothing but a list which contains the corresponding WWPN to which the FC-ID that was assigned.
* The FCNS database is then distributed across the fabric to all the switches.
* All the switches have the same FCNS database. Similar to all SPF database which is same across all the switches.
* Now the end hosts who want to communicate to each other fetch the FCNS database from the Fabric.
* The switch shares the FCNS database to the end hosts.
* End Hosts do a Process Logins also called PLRI.
* Now the end to end SCSI read/write can flow between the initiator and Targets.
* Initiator send a SCSI write to the Target. The SCSI command is addressed to a LUN.
* When the SCSI write is sent out of the Initiator the SCSI commands are addressed to the correct destination FC-ID.
* The Fabric switch receives the FC frame and routes it through the fabric using the Domain-ID of the Destination FC-ID.
* The frame eventually reaches the Target.

###Different Fabric Services are:
* [Principal Switch Election and Domain ID assignment](https://github.com/cciedcguyz/ccie_dc_notes/wiki/Principal-Switch-Election-and-Domain-ID-assignment.)
* FSPF
* FLOGI
* PLOGI
* FCNS
* Zoning
* VSAN
* NPV and NPIV