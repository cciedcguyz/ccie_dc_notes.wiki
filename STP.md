#How is a loop created

    1)	When PC-1 sends a packet the SW1 and SW2 puts a mac entry of PC-1  
    2)	PC-2 is receiving packets from both switches and reason  
        is both switches doesn’t know each other exists  
    3)	SW-1 will receive packet whoch was sent by PC-1 through SW-2 so the source 
        mac of PC-1 changes to port-2 creating mac table to flap continuously  


#Summary

    1) Duplication  
    2) Mac table trashing  
    3) Broadcast storm  


#How to eliminate the above issue.

    1)	Need to find the redundant links  
    2)	Logically block the reduntant port  

    STP is used to achieve the above  and uses BPDU’s to discover the presence 
    of redundant links  

    Below are the different election process in stp convergence  

    1)	Root bridge election  
    2)	Non root bridge  
    3)	Root port  
    4)	Designated port  


#Election process

    1)	All the switches will send BPDU with its own bridge id initially  
        before root bridge is elected  
    2)	The lowest bridge ID becomes the root of the bridge  
    3)	All the other switches are non root bridge  
    4)	Root port is elected on the non root bridge.the port with least cost to  
        reach the root bridge is elected

#Election of root bridge  
    a)	root path cost  
    b)	sender bridge id  
    c)	port-id  
