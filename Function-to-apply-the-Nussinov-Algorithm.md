Import the ts file and call the function calculate_nussinov(sequence), where sequence is the sequence in capital letters you want to know the secondary structure. 

The function gives you a class back.
For example:  
`let nussinov = calculate_nussinov(sequence)`

Elements you can get:  
The sequence: nussinov.sequence  
The length of the sequence: nussinov.length  
The scoring matrix: nussinov.matrix  
All interim results: nussinov.calculations  
The max score: nussinov.max_score  
The backtrace matrix: nussinov.backtrace  
One secondary structure: nussinov.secondary_structure  
  
_may have some typos.. I will check later_  
