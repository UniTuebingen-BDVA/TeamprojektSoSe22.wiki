The following component includes a zoomable and draggable RNA structure:<br>
`import RNAStructure from '/RNAStructure.vue';` <br>
`<RNAStructure <Options>></RNAStructure>` <br>
In theory, the size of the component should be the same as its container. <br>
Grey links represent the backbone of the structure, and red links the newly added ones of the secondary structure.

## Options
The component is highly customizable. These options are possible: <br>
`:secondary-structure=<Boolean>` Decides, if the secondary structure should be visible or not <br>
`:sequence='<String>'` Sets the sequence with length >=5 and <=150 <br>
`:dot-bracket='<String>'` Sets the corresponding secondary structure <br>
`:length=<Number>` Sets the length of a randomly chosen sequence, if no exact sequence is given. As the sequence, it should be >=5 and <=150 <br>
While all combinations are possible, it is suggested to at least define `secondary-structure` and `sequence` OR `length`. <br>
The component with no options at all should return a random sequence with length = 5 and no secondary structure.

## Example

`<RNAStructure :length=12 :secondary-structure="true"></RNAStructure>`<br>
![Random rna length 12](https://user-images.githubusercontent.com/57258671/178148218-12c29659-30c0-4a38-bf88-574c78fae1ce.jpg) <br>
`<RNAStructure :sequence="'AGGAU'" :secondary-structure="false"></RNAStructure>`<br>
![AGGAU without secondary structure](https://user-images.githubusercontent.com/57258671/178298108-bf9091ec-6343-41b9-9065-46a0d6af8fff.jpg)


