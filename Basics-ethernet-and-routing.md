####Question:

    Given a black Box to you to which you do not have access to either its console or configs.
    You are asked to find out if its a HUB/SWITCH/ROUTER. How do you go about solving this?
    You are allowed to connect as many end hosts to the device and allowed to use
    tcpdump/packet crafting tools.

##### To answer the black box question we need to look at the very basics of ethernet forwarding:

Underlying rule is that a Switch will by default work in promiscuous mode which means it will process all the frames received. (Be it an 0xffff or any unicast mac unknown to it) whereas a router will process frames which has a known mac address (0xffff or its own MAC address).

Also how will a l3 switch know how to do a l2 lookup or a l3 lookup. Thats based on the Ethernet D.MAC field. If the DMAC is broadcast (ARP Broadcast) or the switch's own mac address it does a L3 lookup/forwarding, if its broadcast (NON ARP  or any unknown unicast MAC address) it does a l2 lookup/forwarding.

1). If you send a unicast frame from pc1 to pc2 and you consistently receive the frames on pc3 then its said to be a hub. Reason why it cannot be a switch is cauz the switch will NOT flood the frames once it learns. So after initial transmissions you should NOT see the frames of pc1-pc2 in pc3.

2). Another way to find out with the help of 1 pc itself if its a hub or switch is based on the Duplex settings. If you configure Auto as the duplex settings in the pc and then see that it has become half duplex then it should most probably be  a hub because it cannot work in FULL duplex.. If its a Full Duplex then for sure its NOT a HUB.

3). How to find if its a Router or NOT. When you send a L2 & L3 broadcast and you do NOT receive it on the other pc then its either a Router or a switch with a vlan created on it which is not forwarding broadcasts beyond the source vlan.

4). How to narrow it down between a switch or a router: send a packet from a pc1 to pc2 with source mac as pc1 and a destination mac as pc2  and source ip as pc1 and destination ip as pc2. If the packet is received by pc2 then its a switch if its NOT received then its a router.


![Black box topo](https://raw.githubusercontent.com/wiki/cciedcguyz/ccie_dc_notes/blackbox.JPG)
