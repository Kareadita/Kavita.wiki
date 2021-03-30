# How Parsing Works
Kavita groups entities into Series which has many Volumes which has many Chapters which has many MangaFile. A series is something like "One-Punch Man".

For most of Kavita, the grouping is self explanatory, but there are special cases to be made aware of, like Specials or archives that are JUST the series (aka 1 single archive represents the whole Series). For this Kavita employ's 0 volumes and 0 chapters.

A 0 Volume is essentially a catch-all for all archives that don't have volume or chapter information, so specials. Likewise, a special gets put in a 0 chapter and all specials are grouped there.