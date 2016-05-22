**1). What is ARP?**

* Address resolution Protocol.
* Given a IP address it finds out the MAC address of that IP.

**2). Why is ARP needed?**

* IP packets are encapsulated in Ethernet Frames.
* Ethernet Frames use MAC addresses to switch packets within the local segment.
* To send a packet to a particular destination the destination IP is not enough.
* Destination MAC is also needed.
* ARP dynamically learns the MAC address of a given IP.

**3). How ARP works?**

Refer to all the pages about ARP here.

http://www.tcpipguide.com/free/t_ARPAddressSpecificationandGeneralOperation.htm

**4). Does ARP happen everytime?**

* No. The sending host checks if it knows the MAC address of the destination IP.
* It refers to the ARP cache table.
* If an entry is found in the cache then it does NOT do a ARP broadcast. It just reuses the MAC.

**5). How long is the ARP cache maintained?**

* Depends upon the implementation.
* These are soft states which means a timer will run and if it expires the cache is cleaned up?

**6). When is the ARP cache updated?**

* Whenever an ARP request or reply comes the Sender HA and Sender Protocol Address gets updated in the ARP cache.
* So everytime the cache is updated the timer is reset.
* If there was no update to the ARP cache for a particular entry and the timer expired for that entry then the entry is deleted from the cache.

**7). What is the Ethertype for ARP and RARP?**

0x0806 for ARP and 0x0835 for RARP.

**8). When the source IP and Destination IP are in the same network, what will be the Target IP address in the ARP request?**

Try to answer on your own.

**9). When the source IP and Destination IP are in different network, what will be the Target IP address in the ARP request?**

Try to answer on your own.

**10). How does the Host find out if the source IP and Destination IP are in the same network or different network?**

Try to answer it in a white board. You need to tell the exact steps that are involved.

**11). What is RARP?**

* RARP stands for reverse address resolution protocol.
* Its an obsolete protocol.
* It was used long back by diskless systems to get an IP address from the network.
* Since there was no disk in the system no ip address can be stored so the host had to get it from netowrk while bootstrapping.
* Its been replaced by BOOTP and DHCP.

**12). Will RARP assign a subnet mask and Default Gateway?**

No. Its only used to assign a IP address.

**13). How RARP used to work when it was used long back?**

Refer to all pages in this link.

http://www.tcpipguide.com/free/t_ReverseAddressResolutionandtheTCPIPReverseAddressR.htm

**14). What is Proxy ARP.**

* Its a Form of ARP where routers in the network respond to ARP requests with their own MAC address even though the Target IP address is NOT its own IP.
* The Rule to respond to a ARP request is that the TARGET IP in the ARP request should be its own IP address, only then any device will respond.
* When Proxy ARP is enabled the rule is broken. 
* That is Routers with Proxy ARP enabled will respond to the ARP request if it has a routing table entry for the TARGET IP or if its a directly connected subnet (depends on the implementation)

**15). Where is it used?**

Refer to this link.

https://en.wikipedia.org/wiki/Proxy_ARP

**16). What is Gratuitous ARP?**

* When the Sender IP and Target IP are the same that is as that of the sending host in a ARP request then its called as Gratuitous ARP.
* This is Done for 2 reasons. a). Host registration b). Duplicate IP detection.
* In host registration when the router receives the ARP request it will update the ARP cache about he existence of the host and maybe there might be other applications which will use it to learn about the connected hosts.
* If a reply comes for a gratuitous ARP request then it means there is another host configured with the same IP in the network.
