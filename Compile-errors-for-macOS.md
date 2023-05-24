Versions of macOS and Xcode (including the built-in CommandLineTools and Clang) sometimes cause compile problems. 
Encountered errors during compiling (_make_ command) include:
# Encountered errors
(1) ld: unsupported tapi file type '!tapi-tbd' in YAML file '/Library/Developer/CommandLineTools/SDKs/MacOSX13.sdk/usr/lib/libSystem.tbd' for architecture x86_64

(2) lSystem

# Solutions
## The solution of error (1) 
Can be to use Clang instead of gfortran compiler. To do this, one need to open the **_Makefile.build_**, then change the lines of:

`F90 = gfortran`

`FOR = gfortran` 

to be:

`F90 = clang`

`FOR = clang`