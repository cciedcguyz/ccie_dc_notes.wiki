

## How does an initiator communicate to a Target:

* Before we get into fabric services we need to understand what are the steps involved for an end-end communication via SAN

1. Fabric Switches are interconnected. When the switches boot up a principal switch election happens.
2. Principal switch is elected.
3. Each switch is assigned a Domain-ID.
4. FSPF is run and each switch knows how to reach and the shortest path to reach the other switch.
5. End hosts connect to the Fabric and send a host registration which is also called as FLOGI (Fabric Login).
6. The switch which receives the FLOGI requests assigns the FC-ID for that host.
7. The end hosts now share the WWPN. This is called as Port login or PLOGI. This gives the WWPN and FC-ID mapping.
8. PLOGI messages sent by the host are received by the Fiber channel naming service running on the Switch.
9. The FCNS database is built on the switch which is nothing but a list which contains the corresponding WWPN to which the FC-ID that was assigned.
10. The FCNS database is then distributed across the fabric to all the switches.
11. All the switches have the same FCNS database. Similar to all SPF database which is same across all the switches.
12. Now the end hosts who want to communicate to each other fetch the FCNS database from the Fabric.
13. The switch shares the FCNS database to the end hosts.
14. End Hosts do a Process Logins also called PLRI.
15. Now the end to end SCSI read/write can flow between the initiator and Targets.

###Different Fabric Services are:
* Principal Switch Election and Domain ID assignment.
* FSPF
* FLOGI
* PLOGI
* FCNS
* Zoning
* VSAN
* NPV and NPIV