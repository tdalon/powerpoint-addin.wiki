This feature can be run from the TD Add-In Ribbon -> Sharepoint Group-> Check-In.
Document Property used is _TD_SharepointCheckinLoc_.
It will be created the first time you try run the feature.
The value of the property shall contain the url of the parent library folder where the file shall be checked-in. (The File name won't be changed).

What it does?
It will check-out the file for you if needed, before checking-in.
If the check-in action failed (for example because someone else has checked-out the file), you will get a message dialog.
It will ask you if you want to update a PDF version of it at the same location.

This allows to work with a local version of the file and update to Sharepoint with one-click on the button.