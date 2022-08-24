# Overview
The following component provides a pre-initialized clickable Nussinov table with **sequence** as header and zeros on the diagonals. The table also has an EventListener attached to edit cell entries. Additionally, the chosen or generated structure will be rendered alongside the table, first as a primary structure, then as the user chosen secondary structure when traceback stage is done.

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
When only one solution exists (via nussinov.ts), then all traceback steps where case 3 occurs and the score is decremented by 1 are noted, and the traceback / user input phase is stopped when the number of those steps equals the maximum score.

## Functionality: Helper

During the traceback stage, all possible cells are highlighted for the user. The fourth case (Bifurcation) is represented by a gray gradient color scheme, with both possible cells having the same color. This helper is active by default, but can be deactivated by setting the helper prob to `false` in the Start Button component.

## Functionality: Finish Screen

When the user input phase ends as previously described, the accordingly dot-bracket notation is computed (when using a multi-solution) or is constructed while the traceback phase is running (single-solution). Then, the RNAStructure component is reloaded (by changing the associated key), now containing the chosen dot-bracket notation and corresponding secondary structure. Additionally, a small text will display that the solution is correct, and user input will be prevented.


## Basic Example
`import Table from  "./NussinovTable.vue";`   
`<Table sequence="GCAGUG"></Table>`

![image](https://user-images.githubusercontent.com/104799849/179361626-c065e477-5780-487f-9161-b6b652bc77b7.png)



