# Nussinov
## Overview
* The Nussinov algorithm is a simple algorithm that calculates secondary structures that maximize the number of base pairs of an RNA. 
* It's a dynamic programming algorithm.
* It consists of 3 steps: 

> 1. Initialisation
> 2. Recursion
> 3. Traceback

* Four cases are distinguished
> ![10-Figure7-1](https://user-images.githubusercontent.com/94957441/168477648-b8dcfa58-8bda-4a3a-a254-e13e7997407a.png)

## Initialisation
For a sequence A = a1 . . . a_q, of length q, the matrix is initialized as follows:

<img width="194" alt="image" src="https://user-images.githubusercontent.com/94957441/168487704-1134ed0a-c7ef-4105-9b83-7684cbe9b680.png">

### Example
For a given sequenz AUGAC:

<img width="637" alt="image" src="https://user-images.githubusercontent.com/94957441/168488000-93e54ed6-7e39-4bcd-86ff-c162be1dcff4.png">

## Recursion

To score a base pare, one needs a scoring matrix or a common way is to give a canonical base pair the score 1 and everything else gets the score 0:

<img width="278" alt="image" src="https://user-images.githubusercontent.com/94957441/168488216-f1241811-f120-4631-be1d-42a59a6e37af.png">

The recursion is then given by:

<img width="304" alt="image" src="https://user-images.githubusercontent.com/94957441/168488473-ca7da6c2-dd1b-4eba-aaa9-2d4b8d997203.png">

### Example

<img width="653" alt="image" src="https://user-images.githubusercontent.com/94957441/168489032-bdb26545-d5bf-40e3-8131-a73892ed7bb5.png">

<img width="670" alt="image" src="https://user-images.githubusercontent.com/94957441/168489222-a7d6bfe2-1c1b-4de5-9bb4-3c508a94712d.png">

<img width="683" alt="image" src="https://user-images.githubusercontent.com/94957441/168489313-e70406aa-0ea7-413d-8fb5-a85ae7035f05.png">

In the end it looks something like this:

<img width="711" alt="image" src="https://user-images.githubusercontent.com/94957441/168489424-d4a49c07-1465-4a89-a02e-8ec5830ec798.png">


## Traceback

* The Traceback starts in the top right corner.
* To be able to backtrace the matrix properly it is important to remember which positions are generating the maximum score in one cell. 
> can be done similarly to the example above, better would be to fill in a separate backtrace matrix.

### Example
<img width="420" alt="image" src="https://user-images.githubusercontent.com/94957441/168494242-fd75708d-631d-4236-b22d-ea1a8b0f4e75.png">

> Also check out the website of Uni Freiburg, they made a useful tool to calculate secondary structures of RNA using the Nussinov algorithm:
> https://rna.informatik.uni-freiburg.de/Teaching/index.jsp?toolName=Nussinov

## Complexity

* The worst-case perfomance of the algorithm is O(n³)
* The worst-case space complexity is O(n²)
# Other RNA Secondary Structure Prediction Algorithms
## Zuker-Algorithm
 One other algorithm for finding a optimal RNA secondary structure is the Zuker-Algorithm.
Its very similar to the Nussinov-Algorithm except for some points.
* The Zuker-Algorithm computes a optimal secondary structure, by using the minimal free energy under a given thermodynamic system.
* The recursion is about finding the minimal free energy and producing a matrix out of it. 
![image](https://user-images.githubusercontent.com/104798934/168641837-c1bc0463-ff26-46ea-bcbd-1faf6637dda4.png)

Except for these two points the Zuker-Algorithm ist very similar to the Nussinov-algorithm. In terms of biological sense, it is better to use the Zuker-algorithm because it´s gives the user a more stable comparision of two secondary structures by using the minimal free energy method.

