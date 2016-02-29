 #### Basic working of Switch

    Address Learning : When ever a packet is received on a switch the first thing it does is source learning and puts the source mac in the mac table  

    Does a destination mac look-up and if the detination mac is available in the mac table it forwards the traffic on that particular port and if the ddestination mac is not in the mac table then it floods the packet on all the ports in that vlan. This is known as unknown unicast flooding. All host receive the packet and the corresponding host will respond and another mac entry is now created for the destination mac.

 #### What is teh difference between mac table and arp table

   Arp table maintains ip to mac address mapping and will be present in hosts and routers. but the mac table only has the mac address to port mapping.


