**Data Redundancy:**

What it is?

Data Redundancy just takes care of physical hard disk failures. If a hard disk fails and you have RAID (1 or 5) configured then you can recover the data quickly. Remember its ONLY applicable when there is a physical HDD failure.

What it is NOT?

When there is NO HDD failure there data redundancy does not kick in. For example I delete a file then it will be deleted even from the redundant drive. Which means accidental deletions of data is NOT protected by Data Redundancy.


**Data Backup:**

This is where data backup is important. Here when we delete a data accidentally we can still recover the data if there was a data backup taken.


So most Storage systems will need to have redundancy and backup. Redundancy is just a quick way of recovering the data to the current state before the failure happened.

**Version Control:**

Version control is completely different concept. This is used to track each change that went in. Usually used to track software code changes. Example GIT, CVS.


**Question:**

* Does JBOD support physical redundancy?
* Am I safe if my enterprise only has physical redundancy?
* Am I safe if my enterprise has only data backup and no physical redundancy?