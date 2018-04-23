Installation

To install pbl_met you may just copy all the sources in core directory to a location of your choice, then open a terminal session and give the command

    make

within of it.

To check the installation was successful, you should verify the existence of pbl_met.modand pbl_met.a in your local directory; the latter file is the static library containing the pbl_met functions and symbols.

Once you have  pbl_met.modand pbl_met.a available, you may copy them to directories where Fortran module includes and libraries reside on your system, or to the directory where you're developing your application sources.

Fortran compilers provide command line options allowing to specify non-standard locations for library files and module includes: we have not made use of them, in sake of simplicity.

Optimizing for your platform

The makefile provided with pbl_met is minimal, and contains no optimizations, nor platform-specific enhancements.

This is intentional, as addressing all possible platforms would be at least quite difficult.

Nonetheless, you might desire to optimize the pbl_met library for your platform (and compiler). In case, you may want to change the makefile by adding the approprite compiler options.

Using library functions

To use functions and symbols in pbl_met you should first of all make sure to usethe pbl_met module in your source, like this:

    program YourProgram
    
    	use pbl_met
    	
    	implicit none
    	
    	... your code ...
    	
    end program YourProgram

You may then compile your code for example using the command line as

    gfortran -o yrprg YourProgram.f90 pbl_met.a

You may want to add command line options to specify where library and module files are found. Refer to the documentation of your compiler to know which they are.

