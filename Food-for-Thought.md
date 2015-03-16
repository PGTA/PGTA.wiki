* Period deviation should be less than the period length divided by two
* Playing a track without samples bound should just ignore the unbound samples
* Looping samples should not be part of a group
* Samples within a group should share a common period (this isn't enforced but prevents sample starvation) 
* Samples imported into PGTA are assumed to be be high amplitude (this prevents loss of audio quality and prevents clipping)
* L_db = 20 * log_10(p/p0) (p = output power, p0 = default sample volume)
* Replace group schedule pools with a single shuffled sample index vector (saves on memory allocations, and will also prevent starvation in restrictions)
* There is an implicit restriction for all group pairs where both elements of the pair are the same group
* Muted samples are not mixed, but still scheduled
* Add a way to minimize consecutively playing the same sample within a group