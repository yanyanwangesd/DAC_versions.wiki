Follow the steps one by one below:

1. Configure your computer with proper compilers, library linkers, and some command tools. [See more details here.](https://github.com/yanyanwangesd/DAC_versions/wiki/Configure-your-laptop-with-necessary-compilers-and-supporting-software)
   1. for MacOS system, you need XCode, CommandLineTool, GCC, gfortran installed. 
   1. for Windows and Linux systems, you need GCC, gfortran, make, installed. 
1. Install a text editor if you don't have one. Xcode, or Python script editors (spyder, etc.), Programmer's Notepad or other text editors that are working on your system. This text editor must be able to open Fortran files, and text files.
1. Install a visualization tool for VTK files. [ParaView](https://www.paraview.org/) is recommended.
1. Download a DAC package and unzip it to your disk. Hereafter, I will refer to the DAC package folder as the 'DAC main folder'.
1. Open the init.dac file in the DAC main folder with your text editor, set model geometries and parameters in this file. Save all the changes. Some tips for setting the inputs are [here](https://github.com/yanyanwangesd/DAC_versions/wiki/Handy-workflow-to-set-inputs-in-init.dac).
1. In the terminal, `cd` to the NN folder in the DAC main folder, run `make`. This is to compile files in the NN folder to generate a library file.
1. In the terminal, `cd` back to the DAC main folder, run `make`. This is to compile related files in the main folder and generate the program DAC.
1. In the terminal, run `./DAC`. This is to run the DAC program. Note the command is case sensitive in Windows and Linux, meaning that the exact command of `./DAC` should be used. In MacOS, `./dac` or `./DAC`, both works.
1. In the terminal window, warnings, write outputs, or error messages will be shown during the run.
1. ASCII files are stored in the ASCII folder. VTK files are stored in the RUN5 folder. GeoFiles are stored in the RESTART folder. The three folders are under the DAC main folder. 
1. VTK files can be [visualized with ParaView](https://github.com/yanyanwangesd/DAC-weaksurfacelayer/wiki/Visualise-vtk-files-in-Paraview.). [ASCII files](https://github.com/yanyanwangesd/DAC_versions/wiki/ASCII-files-for-post-data-procession) can be read with most programming software. GeoFiles can be read with DAC. 
