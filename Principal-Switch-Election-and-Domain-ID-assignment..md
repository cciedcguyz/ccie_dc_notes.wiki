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

The Domain ID allocation process is not that straightforward. In a nutshell this is what happens:

* Each switch has a configured Domain-ID.
* This configured Domain ID can be Preferred or Static (Described later).
* The Subordinate switches now requests to the Principal switch if it can use that locally configured Domain-ID.
* If the Principal switch accepts it then all is well.
* If the Principal switch does NOT accept it then based upon the Static or Preferred config that was done the subordinate switch will take some action.

Before going further lets try to understand some jargons.

**What is run time Domain-ID?**

* Run Time Domain-ID is the current domain ID that is being used.
* That is if you change a domain id its NOT a run time domain id.
* It will become a run time domain id only in the subsequent restart.

**Is run time only applicable for Domain-IDs?**

* No. This is applicable for other stuffs like priority as well.

**Remember: Whenever you make a change it will NOT take effect immediately. You need to restart some services. Thats what the fancy name of run time means.**

**What is Requested Domain-ID?**

The Domain ID that the subordinate switch requests to the Principal Switch is called as the Requested Domain ID.

**What is received Domain-ID?**

* The principal switch checks whether the requested Domain ID is available or NOT. 
* If its available it assigns the same or else it assigns any thing that is available.
* Whatever is the Domain ID that was assigned by the Principal switch is called as Rececived Domain ID by the Subordinate Switch.

**What is Allowed Domain ID List?**

Conditions of the 


