**1). When do you call it a Type and when do you call it as a Length in the Ethernet Frame?**

There are 2 types of Ethernet Frames:

a). Ethernet II
b). Ethernet 802.3

Ethernet II frames use Type field and Ethernet 802.3 Frames use Length.

Explanation:

* When the Type/Length Field has a numerical value <=1500 then its a 802.3 Frame and if it has a value > 1536 then its called as a Ethernet II frame.

* For a Ethernet II frame EtherType values must be greater than or equal to 1536 (0x0600). That value was chosen because the maximum length of the payload field of an Ethernet 802.3 frame is 1500 octets (0x05DC). Thus if the field's value is greater than or equal to 1536, the frame must be an Ethernet v2 frame, with that field being a type field.

* If it's less than or equal to 1500, it must be an IEEE 802.3 frame, with that field being a length field. 

* Values between 1500 and 1536, exclusive, are undefined.

* This convention allows software to determine whether a frame is an Ethernet II frame or an IEEE 802.3 frame, allowing the coexistence of both standards on the same physical medium.

**2). If the Ethernet Frame has Type then how is Length calculated in the layer 2. AKA how does a switch find out that this is a jumbo frame and drops it.**

When used as EtherType (Ethernet II Frame), the length of the frame is determined by the location of the interpacket gap and valid frame check sequence (FCS).

**3). What is Interpacket Gap?**

Interpacket gap is idle time between packets. After a packet has been sent, transmitters are required to transmit a minimum of 96 bits (12 octets) of idle line state before transmitting the next packet.

**4). If Ethernet 802.3 is used how do we find out what is the Type of the Protocol it carries?**

802.3 Payload will ALWAYS have a 802.2 LLC (Logical Link Control) at the start of the payload. The 802.2 LLC contains a a SSAP (Source Service access Point) and DSAP (Destination Service Access point) which are 1 byte each. This gives the FROM and TO types of upper layer protocols. Analogous to source and destination port numbers in TCP.

**5). What is Ethernet 802.2 SNAP?**

When the DSAP and SSAP of LLC headers contain AA or AB then its payload will contain a 802.2 SNAP header. This is needed if 8 bit LLC header is not enough to support the upper layer protocol. Its NOT mandatory though.

**6). What is the most commonly used Ethernet Frame Format?**

Ethernet-II is the most commonly used.

**7). Name one famous protocol which uses 802.3 Frame format.**

STP/RSTP uses 802.3 frame format.

**3). Why is FCS needed?**

* Its a error detection mechanism in Ethernet.
* The FCS field contains a number that is calculated by the source node based on the data in the frame.
* This number is added to the end of a frame that is sent. 
* When the destination node receives the frame the FCS number is recalculated and compared with the FCS number included in the frame.
* If the two numbers are different, an error is assumed and the frame is discarded. 
* Its not an error correction mechanism where if an error is detected there is NO retransmission by the ethernet layer. Retransmissions are handled by upper layers like TCP.

**4). What is CRC?**

* Stands for Cyclic Redundancy Check
* By far the most popular FCS algorithm is a cyclic redundancy check (CRC), used in Ethernet and other IEEE 802 protocols.

5). Why are Checksums needed in each of the layer 2/layer3/layer 4.


6). What are the different types of Ethernet Frames?

Refer to answer 1.

7). What is Preamble needed?

8). Is Preamble/SFD included in the length of the Frame?

9). Is FCS included in the length of the Frame?
