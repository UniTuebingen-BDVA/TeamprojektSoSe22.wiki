The following container includes a zoomable and draggable RNA structure, computed from a random sequence of a given length and (if requested) one possible secondary structure. <br>
`import RNAStructure from '/RNAStructure.vue';` <br>
`<RNAStructure :length=<Number> :secondary-structure=<Boolean>></RNAStructure>`. <br>
Note that the length must be between 5 and 150, and the nodes are labeled with their name + index, for when the structure is not clearly visible. <br>
Grey links represent the backbone of the structure, and red links the newly added ones of the secondary structure.

## Example

`<RNAStructure :length=12 :secondary-structure="true"></RNAStructure>` could create for example: <br>
![rna_structure](https://user-images.githubusercontent.com/57258671/178148218-12c29659-30c0-4a38-bf88-574c78fae1ce.jpg) <br>
`<RNAStructure :length=12 :secondary-structure="false"></RNAStructure>`: <br>
![rna_without_backbone](https://user-images.githubusercontent.com/57258671/178148871-91be66c0-33b0-4cdd-90de-bdfc7de45bdd.jpg)

