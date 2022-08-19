Import the ts file and call the function calculate_nussinov(sequence), where sequence is the sequence in capital letters you want to know the secondary structure. 

***

We updated the nussinov function to be able to calculate efficiently all optimal solutions.
The old function got replaced by the new one but the class delivers all components as before, so there should not be any conflicts.

There is a little change with the function call itself.  
The calculate_nussinov function now has a second parameter set by default to false.  
This parameter determines if one calculates only one solution or all of them.
(With longer sequences the number of optimal solutions rises fast).   
If you want all optimal solutions, you have to pass the Boolean value true as the second parameter to the Nussinov function, otherwise you only get one solution.   


The function gives one a class back.   
For example:  
`let nussinov = calculate_nussinov(sequence, true)`   

### The Nussinov Class has following the elements:  
The sequence: nussinov.sequence  
The length of the sequence: nussinov.length  
The scoring matrix: nussinov.matrix  
All interim results: nussinov.calculations  
The max score: nussinov.max_score  
The backtrace matrix: nussinov.backtrace  
> Each cell consists of an array with all position variations that result in the cell's score.

One secondary structure (in dot-bracket notation): nussinov.secondary_structure  


All optimal solutions: nussinov.all_tracebacks
> all_tracebacks consists of an array of Traceback objects (Traceback_obj)

### Traceback_obj has the following components:  
The path of the traceback as tuples of consecutive positions: Traceback_obj.traceback_path  
The secondary structure: Traceback_obj.secondary_structure  (in dot-bracket notation) 


If you don't specify the second parameter, you get exactly the same output, just with only one Traceback_obj in the all_traceback array.  
`let nussinov = calculate_nussinov(sequence)`
