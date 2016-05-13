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

* The principal switch checks whether the requested Domain ID is available or NOT (Allowed List described later). 
* If its available it assigns the same or else it assigns any thing that is available.
* Whatever is the Domain ID that was assigned by the Principal switch is called as Received Domain ID by the Subordinate Switch.

**What is Assigned Domain-ID?**

* The terms Assigned Domain-ID is used from the Principal Switch perspective. It is the same as Received Domain ID which is the name given from the Subordinate switch's perspective.

**What is Allowed Domain ID List?**

* Each switch in a Fabric has a Allowed ID list.
* By default, the valid range for an assigned domain ID list is from 1 to 239.
* If you configure an allowed list on one switch in the fabric, it is recommended that you configure the same list in all other switches in the fabric to ensure consistency.
* If NOT configure on one switch and distribute it across all the switches in the fabric using Cisco Fabric Services (CFS) feature.

**When/Where is Allowed ID List used?**

* If this switch is a principal switch, all the currently assigned domain IDs must be in the allowed list.
* If this switch is a subordinate switch, the local runtime domain ID must be in the allowed list.
* The locally configured domain ID of the switch must be in the allowed list.

**Now lets understand how the preferred and Static affects the switch with respect to Domain ID and how everything works in conjunction:**

* When the received domain ID is not within the allowed list, the requested domain ID becomes the runtime domain ID and all interfaces on that VSAN are isolated.

* When the assigned and requested domain IDs are the same, the preferred and static options are not relevant, and the assigned domain ID becomes the runtime domain ID.

**When the assigned and requested domain IDs are different, the following cases apply:**

– If the configured type is static, the assigned domain ID is discarded, all local interfaces are isolated, and the local switch assigns itself the configured domain ID, which becomes the runtime domain ID.

– If the configured type is preferred, the local switch accepts the domain ID assigned by the principal switch and the assigned domain ID becomes the runtime domain ID.

To know more about how this works in Cisco N5K you can refer to this **[config guide](http://www.cisco.com/c/en/us/td/docs/switches/datacenter/nexus5000/sw/configuration/guide/cli/CLIConfigurationGuide/domn.html)**