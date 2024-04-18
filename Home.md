# Welcome to the IOPC wiki!
This page contains a short introduction to the code for generating parallel Input/Output for **_Occam MD_** code.
**IOPC** serves as a tool for facilitating parallel input of the CPU **OCCAM MD** code, starting from the standard OCCAM coordinate input file (_fort.5_). The code reads the standard coordinate input file for OCCAM MD and divides it into a series of _N_ files, ranging from _fort.20+1_ to _fort.20+N_, where _N_ represents the number of _CPUs_ utilized for parallel execution. It's important to note that the other input files (_fort.1_, _fort.3_) required for the correct execution of OCCAM MD remain unchanged from the standard files used for the serial version.

A procedure to make a parallel input is given for two case study: 

1. Mono-component System.

2. Multi-component System.