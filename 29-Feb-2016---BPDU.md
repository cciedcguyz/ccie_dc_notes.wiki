
BPDU
---

Ethernet -2  - Type

802.3 -> Length

how switch decide the received frame type?

If size of frame is <= 1500 than frame type is 802.3 , if size is >1500 type=Ethernet2

 802.3 Frames encapsulation ->      802.3 | LLC | STP

---
BPDU guard, root guard used detect 

if the moment switch receive better bpdu compare to current ,  switch trigger TCN

Topology Change
----------------
Direct  -> 15 +5 sec
Indirect -> 50 Sec
INSignificant

max age timer 300 

if frame come with TCN flag, mac address table entry(other than current traffic) will flash out in 15sec
---

Topology discussed:

Root Port - will not originated the config BPDU, but it do generate TCN BPDU
Designated port - originated the config BPDU

if RB detect the topology change - it generate the Config BPDU with TCN flag set

1-Mar cont
-------------

Switch which detect the toplogy change, it will generate the TCN BPDU and relay to neighbor switch, neighbor switch will send acknowledgement using config BPDU with TCA flag set

once RB receive the TCN BPDU , it generate the config BPDU with TCN flag set , will send to all Non-RB















