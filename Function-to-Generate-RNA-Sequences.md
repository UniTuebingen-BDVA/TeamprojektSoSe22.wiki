Based on the Nussinov algorithm, the function 'meaningfulSeq', with the helper function 'makeSeq', returns a sequence which has a max_score (the upper right field in the Nussinov matrix) of 40% or more in relation to its length.  
However, this only works for sequences between 5 and 150 bases, because above 150 bases the heap limit is reached.  

## How to use:  
From RNA_Generator.ts import and call the function 'meaningfulSeq' with a length parameter between 5 and 150 to get a meaningful RNA sequence.
