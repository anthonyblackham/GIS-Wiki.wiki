GPS logs can be helpful in developing access routes and roads, but it is often inaccurate and a tad messy so the data needs to be cleaned up a bit. I'll detail a few workflows and tools for how that can be done. 

### Consolidate Feature classes

If you have multiple logs on multiple feature classes you'll want to copy all of them into the same feature class.

Once they are consolidated into the same feature class you'll want to simplify the overlaps.

- use the integrate tool to merge multiple overlapping lines. I used 35 feet as my tolerance, but adapt to your level of detail.

You may have to dissolve your roads and then do a multipart to singlepart conversion.

