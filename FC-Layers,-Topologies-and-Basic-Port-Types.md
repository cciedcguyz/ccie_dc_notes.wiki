Why Fiber Channel was selected for SAN?

To known why FC for SAN and to why Ethernet is also becoming popular for SAN click **[here](https://github.com/cciedcguyz/ccie_dc_notes/wiki/SAN-Overview).**

To get a overall understanding refer to this excellent **[tutorial](https://www.iol.unh.edu/testing/storage/fc/tutorial).**

**FC Layers:**

FC is different from OSI or TCP/IP layering. It has its own layers starting from FC-0 to FC-4. Please read more about the the FC-layers in this **[link.](https://www.iol.unh.edu/testing/storage/fc/tutorial#Fibre_Channel_Layers)**

**FC Topologies:**

* FC Point to Point
* FC Arbitrator Loop
* FC Switched Fabric

**FC Point to Point:**

* The Initiator is directly connected to the Target
* There is no Switch or Hub in between the Initiator and the Target.

**FC Arbitrator Loop:**

* This is like Half Duplex in Ethernet.
* Only 1 device can access the network at a given time.
* There are 2 kinds of FC-AL topology.

1. FC Public Loop.
2. FC Private Loop

**FC Public Loop:** An arbitrated loop connected to a fabric (through an FL_port) is a public loop.

**FC Private Loop:** An arbitrated loop with no fabric port (with only NL_ports) is a private loop.

Note: FC Port Types are covered later

**FC Switched Fabric:**

* When a FC switch is connected between an initiator and Target then its called a switched fabric topo.
* Here any device can talk to any device simultaneously.
* Analogous to Full duplex in Ethernet world.

**Basic FC Port Types:**

FC Port Types are defined based on the FC Topology that is in Use.

![FC Basic Port Types](https://raw.githubusercontent.com/wiki/cciedcguyz/ccie_dc_notes/FC%20Basic%20Port%20Types.JPG)

Note: We are introducing only basic port types. As we see other advanced topics we will talk about more port types.

### Pictorial View

![FC Port Types](http://blog.globalknowledge.com/wp-content/uploads/2012/06/fc-1.png)