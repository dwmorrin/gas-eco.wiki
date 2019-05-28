### Purpose of this page

This is a work in progress.  This page should document:
* All functions of the omnibox
* The life cycle of an omnibox value, how it is parsed, whether the program leaves it or deletes it

## Codabar Entry
Below is the process of scanning a codabar

1. The user scans a codabar
2. If the codabar is in the cache (ie. it was registered with a user at last browser refresh) then it checks in that student, otherwise it will open a modal window asking for a netID to register the codabar to
3. The client computer then checks that netID in cache to see if there is a codabar associated with it. If there was not, it proceeds. If there _was_ a codabar already associated with that netID, it opens another modal window asking to confirm that you want to overwrite that user's codabar.
4. Once writing (or overwriting) the codabar to that user is confirmed, it asks the server to update the sheet. If the netID cannot be found (which would mean that the user has been removed from the sheet since last browser refresh) it will throw an error. If the NetID is found, it checks whether there is already a codabar registered for that user. If not, it writes it into the sheet, and then the client checks the user in. If there is a codabar registered for that user it checks two conditions and will proceed if either are true.
    - The "new" codabar is the same as the "old" one
    - The overwrite flag was set when the cache was checked on the client side
5. If one of these conditions is met, the server will write the codabar into the sheet in the row for that user, and then the client will check in the user. If neither are met, it throws an error, since that likely means that someone updated the codabar for that user since the last browser refresh (and it was not updated to the same codabar as the current user is trying to register.

