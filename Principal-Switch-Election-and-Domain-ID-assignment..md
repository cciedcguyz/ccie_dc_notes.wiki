###Principal switch selection phase:

* Any new switch cannot become the principal switch when it joins a stable fabric. Which means its Non Preemptive.

* During the principal switch selection phase, the switch with the highest priority becomes the principal switch.

* If two switches have the same configured priority, the switch with the lower world-wide name (WWN) becomes the principal switch.

* By default, the configured priority is 128. The valid range to set the priority is between 1 and 254. 

* Priority 1 has the highest priority. Value 255 is accepted from other switches, but cannot be locally configured.

* The rest of the switches which were NOT selected as principal switch are called as **sub-ordinate** switches.

###Domain ID assignment:

Note: VSANS will be covered later.

* Domain IDs uniquely identify a switch in a VSAN.
* A switch may have different domain IDs in different VSANs.
* The domain ID is part of the overall FC ID.
