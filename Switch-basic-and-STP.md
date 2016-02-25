####### when multiple host are connected to a switch and are configured with subnet.will the communication between host work ?

     When the host are all in the same subnet then all the host communicate with each other since the switch is a L2 device   and the arp gets resolved.


####### when multiple host are connected to a switch and are configured with different subnet.will the communication between host work ?


    Since the switch is a pure L2 device it floods whatever packets are received on a port to all the other ports in the same vlan. so the end host will receive the arp packet and respond with its mac address since the target ip is its own ip address.