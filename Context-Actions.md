Context actions are actions triggered from the overflow icon ![icon](https://user-images.githubusercontent.com/735851/117048864-13807b00-acd9-11eb-90f2-644f18290924.png) and can be triggered on Library, Series, or Volume/Chapter entities. Some context actions are only available to Admins. **NOTE: All Scan based updates will not re-read the archive if it has not been modified since last scan.**

# Actions

## Library
- Scan Library: Triggers a scan of the underlying library. This is a heavy I/O task that will read and parse each archive file in the folders making up the library and update the database. This will only update cover images if a cover image is not already set in the database. 
- Refresh Metadata: This is similar to Scan Library but it updates all cover images. It is a very slow call due to this, so avoid unless absolutely needed.

## Series
- Scan Library: This triggers the scan library for the library the series belongs to.
- Refresh Metadata: This triggers a refresh of cover image and summary (parsed from comicinfo.xml in first volume) for just this Series.
- Delete: Deletes the series from the Database. A future scan library will pick it back up. Warning: This will delete all progress and ratings associated with the item. 
- Mark as Read: Marks the whole series (all volume/chapters) as read for the current user.
- Mark as Unread: Marks the whole series (all volume/chapters) as unread for the current user.
- Edit: Opens the edit modal to allow modification of metadata around series. 

## Volume/Chapter
- Mark as Read: Marks the whole series (all volume/chapters) as read for the current user.
- Mark as Unread: Marks the whole series (all volume/chapters) as unread for the current user.
- Info: Opens a modal to allow viewing information about the volume and chapters therein.
