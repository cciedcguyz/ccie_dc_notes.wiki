**1). What is a MAC address?**

MAC address is a 48 bit or 6 Byte address assigned to each NIC. Its a unique address assigned to each NIC.

**2). What is the format of the MAC address?**

Depending upon the Type of MAC the Format differs. MACs are either Globally Unique or Locally Administered.

**3). When is a MAC address said to be local or Global?**

When the Second (Penultimate) Least Significant of the Most Significant Byte is set to 0 its said to be Global, if its set to 1 its said to be locally administered.

**4). What is the format of the Global MAC addresses?**

* Its the same 48 bit address.
* The first 24 bits (3 bytes) are OUI enforced if its global otherwise it can be any value.
* OUI stands for Organizationally unique Identifier.
* It identifies the manufacturer of the NIC.

**5). What is the format of the locally administered addresses?**

* Its the same 48 bit address.
* A locally administered address is assigned to a device by a network administrator, overriding the burned-in address.
* Locally administered addresses do not contain OUIs.
* Instead they will contain whatever was configured for the first 3 bytes.

**6). How do you know if a MAC address is multicast or unicast MAC?**

* The least significant bit of the MOST significant Byte if set to 1 then its said to be Multicast. If its set to zero its said to be a unicast MAC.

**Refer to this wiki for more details: **

**https://en.wikipedia.org/wiki/MAC_address#Address_details**