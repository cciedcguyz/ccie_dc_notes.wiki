Routing :- 

static routing : more control 
Dyanmic routing : less control and automatic learning of routes. 
Default routing : 0.0.0.0/0 (gateway of last resort). it can be advertised through static or dyanmic routing.

why we need to routing

-> routers will know only directly connected interfaces
with help of routing protocols, we will know networks connected beyond the routers.


LPR :- long prefix match.
Gateway : to avoid packet drop.

Control Plane :- Basically to populate the routes(RP- ospf,RIB)
Data Plane :- 

Routing Protocols : 

why linkstate or Distant vector.
Distant Vector : initial days, convergence time, number of routers are restricted (15)
why 15 as hop count limit

Distant Vector : 
1) Periodic update (30 sec)
2) Routing By Rumour
3) loop issue

Network full view will not be there or 
Distant Vector :-
works based on Hop Count.
only Bestpath are present in routing table.

No Finite State Machine is present. so we need periodic updates.

link state :- 
Neighbor table (period updates are not required. only hello protocol)
topology table(Entire Database will be maintained) --- it will be same on all the routers
routing table (best path will be installed)

OSPF PACKET :- 
HEllO :
DDP : Database Descriptor 
LSR :
LSU : 
LSA : 

States :- 

INIT :-  
TWO-WAY :- 
EXSTART : 
EXCHANGE :- 
LOADING :- 
FULL :- 

ROUTER-ID :- to uniquely identify the router.


