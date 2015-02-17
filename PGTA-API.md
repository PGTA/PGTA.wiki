* Create a PGTA device with `pgtaCreateDevice()`
	* Returns a device handle (check if it is `nullptr`)
* Application loads track data (protobuf bytes or string from file)
* Call `pgtaCreateTracks() `
	* Pass in device handle 
	* Pass in the number of tracks you would like to create 
	* Pass in the track sources and the output array of track handles
* Call `pgtaGetTrackData()`
	* Retrieves info about the track such as info about the samples and groups 
	* This info can be queried within the struct 
* For each sample name defined in the track call `pgtaBindTrackSample()` to bind some sample data to it
* Create a context with `pgtaCreateContext()`
	* Pass in a config 
* Bind track to context with `pgtaBindTrack()`
* Call `pgtaUpdate()`

Notes:

- Add function pgtaSetActiveTrack()