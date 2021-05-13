# How Parsing Works
Kavita groups entities into Series which has many Volumes which has many Chapters which has many MangaFile. A series is something like "One-Punch Man".

For most of Kavita, the grouping is self explanatory, but there are special cases to be made aware of, like Specials or archives that are JUST the series (aka 1 single archive represents the whole Series). For this Kavita employ's 0 volumes and 0 chapters.

A 0 Volume is essentially a catch-all for all archives that don't have volume or chapter information, so specials. Likewise, a special gets put in a 0 chapter and all specials are grouped there.

# How to get files recognized as Specials?
For a file to be treated as a special, one of the following conditions must apply:
1. A special keyword identifier is found in the filename. Keywords are: Special(s), OneShot, One Shot, One-Shot, Extra, Art Collection, Side Stories
2. No Volume or Chapter information can be found
3. A series can be parsed out correctly OR if no series name found, the file is in a folder (and the folder name will be taken as series name)

The ideal way to have it is storing as [series name]/specials/[special name]. This will allow the special name to be shown in the UI without any other cruft.
![image](https://user-images.githubusercontent.com/735851/118128260-47862b00-b3c0-11eb-82df-7264a18c2e51.png)

