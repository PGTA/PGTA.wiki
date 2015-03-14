* Decrement time left on active groups by the sample delta
 * Keep track of gourds ending this frame
* Fore each sample: 
 * If next play < delta and pass probability check, and (not in group or no group conflict)
  * Add to mix request list
* Sort mix request list by play time (delay)
* Mix all requests 
* Output audio