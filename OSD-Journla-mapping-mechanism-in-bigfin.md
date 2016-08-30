Bigfin automatically takes care of assigning journal disks while OSD creation for ceph cluster. It follows the guidelines provided by Ceph and out of provided disks on a host, it automatically figures out disks to be used as journal and data disks.

The guidelines for using journals are -

* Prefer SSD disks to be used as journals
* Each SSD can be used as journal for at most 4 OSDs
* Rotational disks can works as journal for at most 1 OSD only
* If only rotational disks are available, smaller sized ones are preferred to be used journals (as long as enough space available based on journal size selected for the cluster)
* Default journal size for Ceph clusters is 5GB
* Journal disk for an OSD should reside on the same host

# **Algorithm**

The algorithm which implements the mapping of journal for OSDs goes as below -
### **Case-1: If all the disks for a host are rotational in nature**
* Sort the set of disks in descending order of their size
* If no of disks is odd, leave the last entry in the sorted list as journal mapping cannot be done for all the disks
* Start from the head of the sorted list of disks and map journals from the tail of the list
* For each OSD selected from the head of the list select one journal disk from the tail of the list
* Keep moving till reach the middle of the list and by this time all the OSDs to be created have got their journal disks assigned
* In case of odd no of disks, last disk is left out and the same can be utilized as journal while new disk addition to the host at later stage

[[images/journal_mapping1.png]]

