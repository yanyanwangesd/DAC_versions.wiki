DAC consists of a set of subroutines and library functions that are wrapped into the main program of **DivideAndCapture**. This wiki page explains briefly the functionality of each subroutine and other files in the package. (wiki page under development)

# What's in the DAC package?
A full DAC package folder includes subfolders of _NN_, _RUN5_, _ASCII_, _RESTART_, _HPC_, and a set of .f90 files and other supporting files. 

##  Library file and supporting files in _NN_ folder
This folder stores functions that deal with Delaunay triangulation, stack ordering of grid nodes, and other supporting functions. These are supposed to be "classical" functions that are not to be changed unless necessary. These files are in different programming languages, including Fortran (.f files), C++ and C (.c, .cc), and others. The file **_Makefile_** in this folder specifies how these function files should be compiled into the library file of **_libnn.a_**. The library file **_libnn.a_** will be used in the subroutines of DAC. 

The library is crucial to the successful computation of DAC. It has to be first of all built (compiled) correctly.

To compile/built the library file **_libnn.a_**, one should run the command of _`make`_ in the directory of the _NN_ folder. The successful compilation will generate a set of object files (.o files) and the library file **_libnn.a_** in the _NN_ folder.

Different compile tools (GCC, gfortran, clang, etc) would build the library slightly differently. Errors may happen if one use the library file that is built on another pc/operation system. Solution is to always build the library file on your own system. 

 
##  .f90 files in the main folder
These files are Fortran 90 files with the main program of **_DivideAndCapture.f90_** and the subroutine files. I am going to explain these subroutines according to the order that they are used in the main program. 
* _**DivideAndCapture.f90**_. It is the main program that specifies the sequence order and conditions of subroutines to be used. 
* _**floader.f90**_. It is the subroutine to read the input values. It reads the **_init.dac_** file and assign values to the variables and parameter arrays that are used in other subroutines. 
* _**initialize_parameters.f90**_. It is the subroutine to initialize the parameter values. Scalar parameters of channel head area, calculate at what length the channel slope will become steeper than the imposed channel head, and print warnings for certain conditions. 
* _**initialize_geometry.f90**_. It is the subroutine to allocate space and type for geometry variables, mostly they are pointer arrays. Geometry variables include the number of initial nodes, the maximum number of grid nodes, node coordinates (x, y, z), and attributes attached to nodes (uplift, advection, erodibitlity, precipitation, erosion rate, local contributing area, and etc), grid parameters (neighbour nodes, neighbour triangles, and etc). In this subroutine, randomness is given to generate the initial triangular grid.  
* _**reinit_geometry.f90**_. It is the subroutine that reads in the restart topography and river file to re-initialize the geometry variables.  
* **_set_params_as_function.f90_**. It is the subroutine that assigns values to geometry variables, in particular, the uplift, advection, precipitation, erodibility, and elevation according to the polynomial functions that are defined in the _**init.dac**_ file. 
* _**calculate_delaunay.f90**_. It is the subroutine that calculates the Delaunay triangle grid.
* **_find_network.f90_**. It is the subroutine that finds the receiver and donor relationship of nodes, and updates them in the geometry pointer arrays.  
* **_find_precipitation.f90_**. It is the subroutine that 


##  Makefile

##  File init.dac 

## _HPC_folder

## _RUN5_ folder

## _ASCII_ folder

## _RESTART_ folder

