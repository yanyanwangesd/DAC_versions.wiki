# subroutine _add_remove_nodes _

The neighbour array geometry%nn is not updated together with **geometry%nb**, or network%receiver, and others when add or remove one node. This may cause problems, especially for node removal, or manually assigning receiver relationships based on the neighbour array **geometry%nb**. It ...

