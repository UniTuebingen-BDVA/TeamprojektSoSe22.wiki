# Overview
The following component provides a pre-initialized clickable Nussinov table with **sequence** as header and zeros on the diagonals. The table also has an EventListener attached to edit cell entries.

## Basic Usage
`import Table from  "./NussinovTable.vue";`   
`<Table sequence="<seq>"></Table>` where `<string>` is a valid RNA sequence, using the following chars as bases: "A", "U", "C", "G".  


## Functionality: Filling the matrix
When initialized, the matrix's cells, except the header, is clickable. When clicking a matrix, it will first check if the cell is in the upper triangle, then if it is along the diagonal. It then prompts a user input, which is compared to the correct value, as given by the Nussinov Matrix, and gives feedback to the user if the feedback was not correct. If the value was correct, it is then entered into the matrix.

## Functionality: Traceback
To verify the Traceback, we check if two cells are sequential and part of the overall Traceback path.
The user must click on 2 cells, which are then checked.
To make this clear, the first cell is colored light blue when clicked.
If the user clicks on the second cell and both cells belong to the traceback, both will be colored red.

## Basic Example
`import Table from  "./NussinovTable.vue";`   
`<Table sequence="GCAGUG"></Table>`

![image](https://user-images.githubusercontent.com/104799849/179361626-c065e477-5780-487f-9161-b6b652bc77b7.png)



