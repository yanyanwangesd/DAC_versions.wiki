The variables in DAC are stored in modules which are defined in 'module_definitions.f90'.
The following gives a brief overview of some the variables in modules and what they are used for, based on the branch DAC_general_text_input.

**Generally: a variable 'val' of the module 'mod' can be accessed from anywhere in the model via 'mod%val'**
(provided the respective module is imported in the subroutine)


### Module GEOMETRY (geom)

* **nnode** integer, total number of nodes in the working model

* **nnode_max** integer, maximum number of nodes allowed, initialized as 5*nnode (may vary in different branches)

* **nnmax** integer, maximum number of neighbour nodes per node, initialized as 12 (a node is a neighbour if they are connected in the triangulation)

* **xl, yl, zl** double, spatial extent of domain in x and y direction
maximum elevation of inital landscape

* **x,y,z,u,v,w** arrays, length nnode_max. x,y,z location and elevation of node. u,v,w velocities in respective diretions.

* **fix** array length nnode_max, stores information if point is boundary point. 0 for non-boundary (inner) points. 1, 2, 3 or 4 for left,  right, lower and upper boundary (assuming a rectangular geometry).

* **nb** array length nnode, stores the number of neighbours of a node. A neighbour means it shares a same triangle with the node of interest.

* **nn** pointer array, stores the kth neighbour of a node. for example, nn(k,i).



### Module DELAUNAY (del)
Stores the triangulation

* **ntriangles** number of triangles
* **icon** array, dimension [3,ntriangles]. Row i of icon contains the three nodes forming triangle i.
(e.g. icon(:,17) = 3,5,6, meaning that triangle 17 is formed by nodes 3, 5 and 6.)
* **neighbours** array, dimension [3,ntriangles]. Row i of neighbours contains the indices of the three triangles neighbouring triangle i.


### Module NETWORK (netw)
* **nnode** integer, number of nodes, is often (always?) equal to geometry%nnode
* **ndon** array, length network%nnode, number of donors for each node (can be more than one!)
* **donors** array, nnode rows and some coloumns (enough). Is initialized with 0s. donors(:,i) has exactly ndon(i) nonzero entries consisting of all donor nodes, rest is zero. 
For example: Node 5 has 3 donors: 1,7 and 19. That means ndon(5)=3 and donors(:,5)= 1 7 19 0 0 0 ...
* **receiver** array, length nnode. receiver(i) stores the receiver of node i. Following the previous example, receiver(1) = receiver(7) = receiver(19) = 5. We don't know the receiver of 5. The receiver can be 0, in case of no receiver (e.g. for boundary nodes).

### Module STACK
* it stores the topological order of nodes. Topological order means a downstream node is always at a lower order than its upstream node. 
* **order**, the topological order of nodes. For example, if order(k)=i, that means the node i is at order kth. 




