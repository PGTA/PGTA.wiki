* Any sample within a group cannot be scheduled at the same time as another sample in the same group.
* In the composer a group can specify a set of neighbouring groups _N_
* Each sample can only be part of one group
* A serialized sample will contain a UUID for its group _G_ as well as a set of UUIDs _N_ for the neighbours of _G_
* When scheduling a sample the PGTA Scheduler will check to see if the samples group _G_ is currently playing or if any of the groups in _N_ are playing  