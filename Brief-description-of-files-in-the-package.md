DAC consists of a set of subroutines and library functions that are wrapped into the main program of **DivideAndCapture**. This wiki page explains briefly the functionality of each subroutine and other files in the package. (wiki page under development)

# What's in the DAC package of the main branch?
Assume you download the full DAC package from GitHub. A full DAC package folder includes subfolders of _NN_, _RUN5_, _ASCII_, _RESTART_, _HPC_, and a set of .f90 files and other supporting files. Note that the subfolder _RUN5_, _ASCII_, _RESTART_ will be created with successful compilation if they were not initially in the main DAC package folder.

##  File _**init.dac**_ in the main folder
This file is the input file. Parameter and variable values can be assigned here. 

In general, users have to specify (1) the numerical parameters including the model run time, time step, output frequency, and etc. (2) the initial grid parameters including the number of grid nodes on x-direction, y-direction, the domain size, the initial random elevation range, and etc. (3) the dynamics of grid including maximum length or area to remove or add nodes, and etc. (4) boundary behaviours, including constant elevation, advection, and etc. (5) basic parameters for the stream power incision law, hack's law. (6) polynomial functions to define variable values as a function of space. The variables include uplift, advection, height, erodibility, precipitation. The space variables are x, y and z(the elevation).

Different branches have slightly different variables and parameters to set in this file. 

Users should set up this file properly for a successful and reasonable model run.

##  .f90 files in the main folder
These files are Fortran 90 files with the main program of **_DivideAndCapture.f90_** and the subroutine files. I am going to explain these subroutines according to the order that they are used in the main program. 
* _**DivideAndCapture.f90**_. It is the main program that specifies the sequence order and conditions of subroutines to be used. 
* _**floader.f90**_. It is the subroutine to read the input values. It reads the **_init.dac_** file and assign values to the variables and parameter arrays that are used in other subroutines. 
* _**initialize_parameters.f90**_. It is the subroutine to initialize the parameter values. Scalar parameters of channel head area, calculate at what length the channel slope will become steeper than the imposed channel head, and print warnings for certain conditions. 
* _**initialize_geometry.f90**_. It is the subroutine to allocate space and type for geometry variables, mostly they are pointer arrays. Geometry variables include the number of initial nodes, the maximum number of grid nodes, node coordinates (x, y, z), and attributes attached to nodes (uplift, advection, erodibitlity, precipitation, erosion rate, local contributing area, and etc), grid parameters (neighbour nodes, neighbour triangles, and etc). In this subroutine, randomness is given to generate the initial triangular grid.  
* _**reinit_geometry.f90**_. It is the subroutine that reads in the restart topography and river file to re-initialize the geometry variables.  
* **_set_params_as_function.f90_**. It is the subroutine that assigns values to geometry variables, in particular, the uplift, advection, precipitation, erodibility, and elevation according to the polynomial functions that are defined in the _**init.dac**_ file. 
* _**calculate_delaunay.f90**_. It is the subroutine that calculates the Delaunay triangle grid.
* **_find_network.f90_**. It is the subroutine to find the donor and receiver relationship of grid (river) nodes based on the steepest descent algorithm at the beginning of a model, or it is used to find the neighbour nodes list. The iflag in the input decides which function it plays.
* **_find_precipitation.f90_**. It is the subroutine that prescribes orographic precipitation. Currently, the orographic precipitation is not fully implemented. This function is not used in every branch of DAC. 
* **_find_polygon_surface.f90_**. It is the subroutine that calculates the surface area attached to each grid node. The surface area is **NOT** the upstream drainage area of this grid point. The surface area is the local contributing area (flowing) to the grid node. It is calculated from the Voronoi cells. 
* **_reboundary.f90_**. It is the subroutine to re-assuring the four corner grid nodes are labeled correctly. Currently, DAC only simulates rectangular domains. So four corner grid nodes will define the rectangular domain. These four grid nodes must be labeled correctly for calculations and node movement. 
* **_find_order.f90_**. It is the subroutine that calculates the stack order of all grid nodes. The stack order decides the order of the sequence of erosion calculation of nodes. The stack order is one of the fundamental algorithms of fluvial erosion calculation of DAC. See the related paper of [Braun and Willett (2013)](https://www.sciencedirect.com/science/article/pii/S0169555X12004618) for technical details. 
* **_find_strahler.f90_**. It is the subroutine to find the strahler order of rivers. 
* **_find_catchment.f90_**. It is the subroutine to find the outlet node of each node. In DAC, a node either flows to another node (its receiver), or it is a local minimum (meaning that it flows to nowhere, like a closed lake). For a node that flows to nowhere (defined as having no receivers), it plays as the outlet of a catchment. 
* **_uplift_and_advect.f90_**. It is the subroutine to update the x, y coordinates due to advection, and z due to uplift of grid nodes.
* **_captures_and_divides.f90_**. It is another fundamental algorithm of DAC. This subroutine calculates the precise divide location and height from grid (river) nodes. If no divide is found between two grid (river) nodes, a capture event is recorded. See the DAC model paper of [Goren et al (2014)](https://onlinelibrary.wiley.com/doi/full/10.1002/esp.3514) for details. 
* **_add_remove_nodes.f90_**. It is the subroutine to dynamically remove or add nodes to the model. This subroutine is likely to cause some grid remeshing problems. 
* **_find_discharge.f90_**. 
* **_erode.f90_** 

 
*  ...
* ... to be continued.

##  File **_Makefile_** in the main folder
This is the file that specifies the rules for compiling the .f90 files in the main folder and creates the executable program DAC. For example, which .f90 file needs to be compiled, the compiler to be used for each type of file, the libraries to be used (including the static libraries in the _NN_ folder, and some system libraries). And some basic commands, for example, the `make clean`, `make resclean`, and etc. 

The file _**Makefile.build**_ is the supporting file for _**Makefile**_ that specifies the compilers, libraries and build rules. 

Different compilation platforms and their versions, for example, the XCode clang in macOS system, would potentially have compatibility problems when compiling. Users may check for individual errors or warnings for their system. 

## _RUN5_ folder
This folder will store the output .vtk files of the landscape of rivers, the river network, the divide, and the fine landscape that combines both river elevation and divide elevation. These .vtk files can be visualized in the software of ParaView. Some basic visualization tips in ParaView can be found [here on another wiki page](https://github.com/yanyanwangesd/DAC-weaksurfacelayer/wiki/Visualise-vtk-files-in-Paraview.). 

Note this folder will be created with successful compilation if it is not initially in the main DAC folder. 

## _ASCII_ folder
This folder will store the output ascii files of grid nodal attributes, divide, and river network-related attributes. These files can be post-processed for detailed model analysis. Files and some general info can be found [here](https://github.com/yanyanwangesd/DAC_versions/wiki/ASCII-files-for-post-data-procession). 

Note this folder will be created with successful compilation if it is not initially in the main DAC folder. 

## _RESTART_ folder
This folder will store files named after the prefix of 'GeoFile'. These files store the grids, nodal attributes, river network and other important model parameters of user-prescribed model steps. These files can be used as the initials (topography) to restart the model at a specified timestep. 

Note this folder will be created with successful compilation if it is not initially in the main DAC folder. 

## _HPC_ folder
This folder stores files that specify the rules for (batch) running models on high-performance computation clusters (hpc) of [ETH Euler](https://gitlab.ethz.ch/esd_public/DAC_release/-/wikis/hpc). 

This folder and the inside files are **NOT** necessary for using DAC on individual PCs. But may be used for hints of building and batch-running multiple DAC models on HPCs. 


##  Library file and supporting files in _NN_ folder
This folder stores functions that deal with Delaunay triangulation, stack ordering of grid nodes, and other supporting functions. These are supposed to be "classical" functions that are not to be changed unless necessary. These files are in different programming languages, including Fortran (.f files), C++ and C (.c, .cc), and others. The file **_Makefile_** in this folder specifies how these function files should be compiled into the library file of **_libnn.a_**. The library file **_libnn.a_** will be used in the subroutines of DAC. 

The library is crucial to the successful computation of DAC. It has to be first of all built (compiled) correctly.

To compile/built the library file **_libnn.a_**, one should run the command of _`make`_ in the directory of the _NN_ folder. The successful compilation will generate a set of object files (.o files) and the library file **_libnn.a_** in the _NN_ folder.

Different compile tools (GCC, gfortran, clang, etc) would build the library slightly differently. Errors may happen if one use the library file that is built on another pc/operation system. Solution is to always build the library file on your own system. 

# What's in the DAC package of the raster-nonlib-input branch?

[Documentation of DAC-rasterinput.pdf](https://github.com/user-attachments/files/23100561/Documentation.of.DAC-rasterinput.pdf)





