Versions of macOS and Xcode (including the built-in CommandLineTools and Clang) sometimes cause compile problems with GCC. 

# Encountered errors
Encountered errors during compiling (_make_ command) include:

Error (1) ld: unsupported tapi file type '!tapi-tbd' in YAML file '/Library/Developer/CommandLineTools/SDKs/MacOSX13.sdk/usr/lib/libSystem.tbd' for architecture x86_64

Error (2) lSystem

Error (3) ... to be updated

# Solutions
## The solution of error (1) 

Error (1) occurred for macOS Ventura 13.4, Xcode 14.1, GCC 12.3. This error can be to solved "brutally" by using Clang instead of gfortran compiler to generate the executable file DAC. To do this, one need to open the **_Makefile.build_**, add two lines after the line 'F90 = gfortran':

`F900 = clang`

`FOR0 = clang`

Then in the file **_Makefile_**, after the line `DivideAndCapture:	$(OBJECTS)
	$(F90)  $(OPTIONS) $(OBJECTS) $(LIBS) -o DAC `

add one more line of `DivideAndCapture:	$(OBJECTS)
	$(F900)  $(OPTIONS) $(OBJECTS) $(LIBS) -o DAC `

This can solve the compile error but will give a warning of overwrite the dac file:

_Makefile:75: warning: overriding commands for target DivideAndCapture_

_Makefile:72: warning: ignoring old commands for target DivideAndCapture_

This warning can be ignored as it doesn't affect the compilation and execution. 
## The solution of error (2) 
## The solution of error (3) 
