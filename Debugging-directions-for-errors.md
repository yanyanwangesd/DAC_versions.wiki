# subroutine _add_remove_nodes_ 

The neighbour array geometry%nn is not updated together with **geometry%nb**, or network%receiver, and others when add or remove one node. This may cause problems, especially for node removal, or manually assigning receiver relationships based on the neighbour array **geometry%nb**. 

Example 1, in a remove node loop, a node (lets call it Rnode 1) which is not the last node the full grid node array has to be removed, then remove it, update the arrays of geometry%x, geometry%y, geometry%z,....,network%receiver. After this node is removed, spot another node that has to be removed. Lets call it a Rnode 2. The Rnode 2 removal has to update the receivers for its donors. But donors only connect to the neighbours. Since the neighbour list geometry%nn was not updated in the previous loop Rnode 1 removal, then it is likely that donors of Rnode 2 will be connected to a node that doesn't exist in the node array any more. This problem may propagate to the subroutine of find_order, and generate the error of "missing node in stack" 

