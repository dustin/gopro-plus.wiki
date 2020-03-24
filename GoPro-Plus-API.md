Much of the GoPro Plus API has been figured out so far.  There's a lot you can do!  However, I'm not doing all of it currently because I've not needed to just yet.

## Implemented

* Media
* * List
* * Get (metadata)
* * Modify
* * Delete
* * Download

## Understood, but not implemented

* Shares
* * List
* * Create
* * Modify
* * Delete

* Devices
* * List

## Not Understood

Media uploading appears to be a somewhat complex process that involves determining an identifier, setting up the metadata, splitting the media into some number of chunks, uploading the chunks, and then updating the final state of the metadata to initiate transcoding.  This would be useful to understand, but I've not put the time in yet.