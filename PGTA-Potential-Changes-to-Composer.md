* Change sample "frequency" to "period"
* Should sample period be a float for seconds or a unsigned int for milliseconds?
* Change sample period to be a range rather than a single value
* Add something to toggle whether you want the sample period to be a range (if not assign the upper bound to the lower bound and hide the upper bound)
* Add something to toggle whether a sample should loop (if it is looping, disable the ability to change period, and set the upper and lower bound to 0
* We also need to change the volume multiplier to be represented in decibels. It will probably need a rename to be more clear.