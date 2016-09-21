This feature can be run from the TD Add-In Ribbon -> Sharepoint Group-> Check-In.
Document Property used is _TD_SharepointCheckinLoc_.
It will be created the first time you try run the feature.
You can view custom document properties from the `View Document Properties` button on the ribbon in the Group 'Misc'.
The value of the property shall contain the url of the parent library folder where the file shall be checked-in. (The File name won't be changed).

What it does?
It will check-out the file for you if needed, before checking-in.
If the check-in action failed (for example because someone else has checked-out the file), you will get a message dialog.
It will ask you if you want to update a PDF version of it at the same location.

This allows to work offline with a local version of the file within a folder structure (not flat in the SharePoint Drafts directory) and update to SharePoint with one-click on the button. For example I use to copy the files I work on under a '_work' directory.