Attendees: Stuart MacGillivary, Jeff Adams, Giuseppe Masetti, Glen Rice

# Meeting Notes:
1. We reviewed scripts that were developed to reflect grouping by type (elevation, uncertainty, etc) to save on space.  These appear to have a positive effect on the file size.

2. Grouping by type rather than tile introduces complexities with duplication of information for specific tiles (elevation and uncertainty tiles carry the same georeferencing information).  Stuart created array to carry the georeferencing information above of the type grouping nodes.  This helps solve the ambiguity / duplication problem but is not as intuitive as the tiling grouping with the attributes containing the georeferencing information.

3. Compression still has not been explored extensively.  The work looking at the block size previously conducted by SAIC was discussed.  The likely effects of compression and block size on the original regular array with lots of repeated values are more apparent than for the refinements scheme.

4. We all agree that more work is needed to look at compression with the various schemes before making any recommendations.

# Homework
A. Stuart will update the scripts to include compression.

B. Glen will begin building tables / plots / summaries with the various methods and files with differing compression.

C. We will begin to summarize our findings and different approaches in a Wiki for references by the larger ONS working group.

D. We agree that new scripts or changes will be done through a pull request to follow Open Source best practices.
