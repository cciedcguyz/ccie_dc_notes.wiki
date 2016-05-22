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

**2). If the Ethernet Frame has Type then how is Length calculated in the layer 2.**

When used as EtherType (Ethernet II Frame), the length of the frame is determined by the location of the interpacket gap and valid frame check sequence (FCS).

**3). What is Interpacket Gap?**

Interpacket gap is idle time between packets. After a packet has been sent, transmitters are required to transmit a minimum of 96 bits (12 octets) of idle line state before transmitting the next packet.

* Frames do not travel down the wire one immediately after another.
* A slight silence is between them, which is called an Inter Frame Gap.
* The gap represents the time it takes to transmit 12 bytes of data and so it is a different length of time for different grades of Ethernet networks.
* Fast Ethernet requires a gap of 9.6 microseconds and Gigabit Ethernet requires a minimum gap of 0.096 microseconds.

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

**5). Why are Checksums needed in each of the layer 2/layer 3/layer 4.**

* In short. TCP does end-end check and IP does only Header Checksum.

* TCP/IP does NOT know what type of data link is going to be used. Datalink layer can be anything (other than ethernet) and maybe it does NOT have any Error checks.

* To avoid all those assumptions and to exactly pin point at which layer the data was corrupted, each layer has a checksum.

* In the early days of computer networking and the Internet, there were many data link and physical layer protocols that are not as reliable as the ones we have today. So the probability of a fault was high.

* These were some of the compelling reasons why we

https://www.quora.com/Why-do-we-do-error-checking-at-both-the-TCP-layer-as-well-as-the-data-link-layer-through-Checksum-and-CRC-respectively

**6). What are the different types of Ethernet Frames?**

Refer to answer 1.

**7). Why is Preamble needed?**

The preamble functions like the outriders in a presidential motorcade. They tell everyone ahead to wake up and pay attention: something important is coming. Apart from being a "get ready" notification, the preamble also serves as a clock synchronization device. Bits are represented as an electrical voltage -- high or low. The receiver needs to keep pace with the standard interval, because it is only with a regulated clock that it can tell where one bit ends and the next starts. A 10101010 signal is easy to detect, but a 11111111 signal might be interpreted as 1111111 if the receiver's clock is set too slow. The preamble demonstrates the pace of arriving data and repeats the 1010 pattern long enough to enable the receiver to set its clock.

**8). Is Preamble/SFD included in the length of the Frame?**

No They are NOT included.

**9). Is FCS included in the length of the Frame?**

Yes. FCS is included as part of the Frame Length.

**10). What is a RUNT?**

* In networks, a runt is a packet that is too small.
* For example, the Ethernet protocol requires that each packet be at least 64 bytes long.
* In Ethernet, which operates on the idea that two parties can attempt to get use of the line at the same time and sometimes do, runts are usually the fragments of packet collisions.
* Runts can also be the result of bad wiring or electrical interference.

**11). What is a Jumbo Frame?**

* The Ethernet frames which has a payload  > 1500 Bytes are called as jumbo frames.
* Conventionally, jumbo frames can carry up to 9000 bytes of payload

**12). What are baby Jumbo Frames?**

* Baby giant or baby jumbo frames are Ethernet frames that are only slightly larger than allowed by the IEEE Ethernet standards.
* Baby jumbo frames are for example required to enable IP/MPLS over Ethernet to deliver Ethernet services. 

**13). What are super jumbo frames?**

* Super jumbo frames (SJFs) are generally considered to be frames that have a payload size of over 9000 bytes.

**14). How does a switch find out that this is a jumbo frame and drops it.**

* There is a EtherType field for a jumbo frame to identify jumbo frame.
* If it does'nt support it it will drop I guess (not sure).