Attendees: Glen Rice, Giuseppe Masetti, Stuart MacGillivary, Jeff Adams

# Meeting Notes:
1. Discussion / overview of scripts added by Giuseppe to repository.  These scripts take existing BAGs with variable resolution refinements and restructures the refinements into tiled subgroups.  This updated structure is then easily visualized with [BAG Explorer](https://www.hydroffice.org/bag/main).

2. This structure is appealing as the tiles are each more or less mini-BAGs with the additional information stored in the group attributes.

3. File size appears to double, however, and this is problematic.  What is a reasonable file size increase for this additional convenience?

4. Removing empty tracking lists for each tile saves some space.

5. The structural overhead associated with each tile appears to be on the order of ~1.5 KB.  Is this inherent or is there something smart we can do to reduce this overhead?

6. The BAG API could provide this view of the data from the current structure, but that would not serve other readers.

7. We need to investigate how this structure impacts compression as all work thus far has not worked with compressed data sets.

8. We could also remove some attributes from the tile group as this information is available in the data (number of rows and columns).

9. We could try to organize the data by layer (elevation, uncertainty, etc) rather than by tile which might reduce some of the structural overhead.

10. This format would work well for building tiles with the same resolution within the BAG.  The overview could be very coarse with the tiles being at full resolution.  This would allow BAGs to cover large areas with sparse data efficiently.

11. We will have three active scripts.  

    a. One that maps attributes 1:1 from the old structure named "groups_by_super_cells.py".

    b. One that maps attributes from the old structure to the tile groups, but does not include empty tracking lists or the number of rows or columns for each tile in the group attribute.  An additional attribute will be added to each group that described a "Group ID" that allows for the grouping of tiles into larger sets.  This script is called "groups_by_super_cells_with_enhancements.py".

    c. One that works the same as (b), but also adds CF conventions to each tile so that each can be used standalone.  This script is called "groups_by_super_cells_with_CFconventions.py".

12. Giuseppe offered to create the script with CF conventions and update the other scripts to be as described above.

# Homework:
A. How much of an increase in size is okay?

B. Investigate HDF5 compression and this tiled structure.

C. Find resources to understand ways to save on HDF5 structure overhead.

# Actions taken:
- This [PR](https://github.com/OpenNavigationSurface/refinements_experimentation/pull/5) implements 11.a and 11.b.
- This [PR](https://github.com/OpenNavigationSurface/refinements_experimentation/pull/6) implements a variation of 11.c after Even Rouault (GDAL) feedback: the georeferenciation is available, but does not follow CF convention.
