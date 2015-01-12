## Sample Transitions
* Same sample do an interpolation (e.g. linear) between the volumes
* Same sample do an interpolation (e.g. linear) between the scheduling frequencies
* Simple fade in/out volume

## Groups - Samples within a group do not play at the same time
* Each group has a list of symbols. If a group from another track contains a common symbol the groups will not play together. 
    * Use group names as the symbols.
* Have a project file with configs to specify these restrictions.
* Implement a starvation algorithm for groups between tracks.

## Notes: 
* Might want different types of interpolation with a way in the composer to modify a graph representing the interpolation
* Have a function to start and stop transitions
    `StartTransition() StopTransition()`
* Cannot start a transition if a transition is in progress
* If a transition is stopped prematurely interpolate the rest of the current transition and queue the next transition