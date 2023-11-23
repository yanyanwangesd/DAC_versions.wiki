The variables in DAC are stored in modules which are defined in module_definitions.f90
The following gives a brief overview of the variables in some modules and what they are used for, based on teh branch DAC_general_text_input.


### Module GEOMETRY (geom)

* **nnode** total number of nodes

* **nnode_max** maximum number of allowed nodes (initialized as 5 times nnode)

* **nnmax** maximum number of neighbour nodes per node

* **xl, yl, zl:** double, spatial extent of domain in x and y direction
maximum elevation of inital landscape

* **x,y,z,u,v,w:** arrays, length nnode_max. x,y,z location and elevation of node. u,v,w velocities in respective direcitons.


### Module DELAUNAY (del)
Stores the triangulation

* **ntriangles** number of triangles
* **icon** array, dimension [3,ntriangles]. Row i of icon contains the three nodes forming triangle i.
(e.g. icon(:,17) = 3,5,6, meaning that triangle 17 is formed by nodes 3, 5 and 6.)
* **neighbours** array, dimension [3,ntriangles]. Row i of neighbours contains the indices of the three triangles neighbouring triangle i.


### Module NETWORK (netw)

 
