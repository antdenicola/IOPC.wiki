Installing IOPC is a straightforward process. First, ensure that a Fortran compiler is properly installed on your system. If it isn't, you can refer to these links for installation instructions ([gfortran](https://fortran-lang.org/learn/os_setup/install_gfortran/), [Intel_Fortran](https://www.intel.com/content/www/us/en/developer/tools/oneapi/fortran-compiler.html)).

Once the Fortran compiler is set up, download the code into a convenient directory. If you've downloaded the _zip_ file, simply unzip the archive: `unzip IOPC-main.zip`. Then:

**1.** Navigate to the main directory using the command `cd IOPC-main`. 

**2.** Compile the code by executing `make -f Makefile`. 

**3.** Upon successful compilation, you should find the executable file named `iopc` in the list of files.

