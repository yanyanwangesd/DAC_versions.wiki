DAC outputs ASCII files for post data processing. These files are stored in folder of _ASCII_. Please note that each individual DAC branch may have different outputs of ASCII files. If you find the individual ascii file is different from what's documented below, it is always helpful to check the subroutine **_write_ascii.f90_** or _**output_z_tau.f90**_ to see how data is written into files.

## file name
ASCII files is named with its content and timestep. For examples, erosion_rate0004500 is the erosion rate at model run 4500 time steps. If time step dt is 100 yrs, then this file stores the erosion rate at model run 450000 yrs. 

## coordinates****
This file stores coordinates of node i. Column 1-3 are: x(i), y(i), z(i). 

## erosion_rate****
This file stores the erosion rate of node i. Column 1 is: erosion_rate(i)

## river_network****
This file stores the donor-receiver pairs of the river network. Column 1 is the donor node, column 2 is the receiver node of column 1. 

## catchment****
This file stores the catchment of nodes. For example, ...

## tau_z****
This file stores hydrology attributes on node i. Column 1-z(i); Column 2-Response time of node tau(i); Column 3- chi star (i), uplift and precipitation corrected; Column 4- normal Chi(i);Column 5-catchment(i), name of the catchment that node i belongs to; Column 6-drainage area (i).

The chi star is uplift and precipitation corrected, it is the Eqn.(5) in _Willett et al.,(2014)_.
The normal chi only normalises for drainage area, it the Eqn.(3) in _Willett et al.,(2014)_.

## delta_tau****
This file stores the chi difference between the two nodes that define a water divide.

## channel_head****
This file stores the analytical solution of channel heads that constrain a divide. So this file stores two channel heads bounding one divide. Column 1-5 are channel head 1; Column 1- x coordinate; Column 2- y coordinate; Column 3- z coordinate; Column 4- discharge; Column 5-chi star. Column 6-10 are channel head 2, same info as head 1 are stored in the same sequence. 

## no_head_connection****
This file stores node pairs (i and j) that on the two sides of a divide. Column 1- index of node i; Column 2- index of node j.

## divides****
This file stores divide coordinates. Column 1-3 are: x, y, z.

## capture_data
This file stores the number of capture events. Column 1- model time run in yrs; Column 2-number of capture events since the beginning of model, thus it is accumulated capture events that have occurred up to the model run time at Column 1. 

Capture events and time is recored in this file when (1) there is new capture events happen within in the current timestep (2) the current timestep is 100s. Capture status is written into this file as long as any of the two conditions is met. 

_Any change in flow direction is counted as a capture event, even when it occurs for a channel head node. Strictly, some of these changes are basin geometry changes, rather than a network topology change, but defined in terms of direction of flow for a node, can also be regarded as topological differences (L. Goren et al., 2014)._

## big_capture_data
This file stores the big capture events. Any capture of a node that its upstream area is dictated by more than one node (ie. this captured node has multiple donor nodes before capture) is saved into this file. Column 1- time of capturing in yrs; Column 2- the basin of the capturing node; Column 3- the basin of the captured node; Column 4- captured area in m2; Column 5- the basin type of capturing node (flow to which boundary, 1-left, 2-right, 3-front, 4-back); Column 6- the basin type of captured node.

## HackData****
This file stores the data that is necessary to calculate Hack parameters. It saves data every desired timesteps. Column 1- the node i; Column 2-the catchment the node i belongs to; Column 3-drainage area of the node, in m2; Column 4- the longest distance upstream, in m; Column 5-strahler order of the node i.
