**There are 2 types of addresses used in Fiber Channel:**

* World Wide Name (WWN)
* Fiber Channel - ID (FC-ID)

##WWN:

**World Wide Names can be classified further:**

* World Wide Node Name
* World Wide Port Name

Based upon the FC device (Initiator/Target/FC switch) the WWN and WWPN are defined.

![WWN and WWPN definition](https://raw.githubusercontent.com/wiki/cciedcguyz/ccie_dc_notes/WWN%20and%20WWPN.JPG)

These are burnt in addresses and its size is 8 bytes.

You can find more about the WWN format in this [link](http://www.techworld.com/tutorial/storage/how-to-interpret-worldwide-names-156/)


In the internet you will see lot of authors saying WWN is analogous to MAC addresses in the Ethernet world. We will explore how they are same and where they differ.

**How MAC and WWN are similar:**
 
* WWN is similar to a MAC address as its a burnt in address
* It is used to identify a device uniquely in the SAN similar to a MAC.

**How MAC and WWN are different:**

* WWN is NOT used when data is being forwarded. That is when you capture the FC data using wireshark and look into it you will NOT see any WWN.

* This means WWN is NOT used for any encapsulation but in Ethernet MAC is used as an L2 encapsulation.

**Then Why do we need WWNN and WWPN?**

* The need for WWNN is NOT clear. It looks like the SAN world does NOT have a set standard like LAN world so each vendor has its own standards. So its NOT clear how WWNN is being used and the need.

* WWPN is used for Zoning (will discuss later about zoning)

**Remember: WWNN or WWPN is NOT used when data is being forwarded in the data frame**

##FCID:

* FCID stands for Fiber Channel ID
* Its analogous to IP address in the LAN world
* Its a logical address
* Each port in a HBA will be assigned with a FCID in other words each WWPN will get a FC-ID

How is FC-ID assigned?

* FC-ID is assigned by the Fabric.
* Each host when it boots up needs to register with the Fabric.
* It is during this time that the FCID is assigned.
* FCID is assigned by the Fabric switch to which the Host is connected.

Who assigns FC-ID in a FC-p2p topology?

* The hosts try to register in the fabric and they fail as there is no fabric in this topo.
* When they fail each host assigns a FC-ID automatically to itself. (Similar to AUTO IP in windows)

###FC-ID Format:

