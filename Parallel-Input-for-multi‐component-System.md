### Introduction.
This section explains how to generate input for 4 CPUs using a standard coordinate input file named `fort.5`. The system under consideration consists of **50** molecules of type **A** and **50** molecules of type **B**, with each molecule being a linear chain comprising **200 bonded particles**. Please, note that run settings and model parameters are defined in standard `fort.1` and `fort.3`.

### Preliminary Operation.
As first, take note of system composition you are considering. The following information, you can find in the `system.info`, are needed:
* Total number of particles composing the system.
* Total number of molecules (in our case is the 50 molecules of A and 50 molecules of B).
* Number of particles composing a single molecule (in our case is 200 particles, both types A and B are equals).
* Number of CPUs we need (in this example we will use 4).

### Make the input
Create a new folder named **4cpu_input** using the command `mkdir 4cpu_input`, and then copy the standard coordinate input file into this directory. To preserve the original coordinate file, rename **fort.5** to **fort.10** during the copy operation: `cp mono/fort.5 4cpu_input/fort.10`. Next, copy the _IOPC executable_ file into the same directory: `cp iopc 4cpu_input/`. Finally, navigate into the **4cpu_input** directory using the command `cd 4cpu_input`.

Once you're in the directory, execute iopc program and follow the instructions that appear on the screen. To execute iopc, type the command: `./iopc`. The code will interactively prompt for the following information. Let's input the appropriate values based on the system we are analyzing.

_The screen will display prompts in a format similar to the following:_
***
`> insert [1] for input program`

`> insert [2] for output program`

`> insert [3] for help`

**1** (choose 1 because we are creating an input)

`> Insert the total number of molecules: `

**100** (50 A + 50 B)
 
`> Insert the total number of particles: `

**20000** (50 A * 200 + 50 B * 200)

`> Insert the total number of molecule A: `

**50**

`> Insert the number of particles in molecule A: `

**200** 

`> Insert the total number of molecule B: `

**50**

`> Insert the number of particles in molecule B:`

**200**

`> Insert the total number of molecule C:`

**0**

`> Insert the number of particles in molecule C: `

**0**

`> Insert the total number of molecule D: `

**0**

`> Insert the number of particles in molecule D: `

**0**

`> Velocity read [1] yes, [2] no:`

**2** (in this example the initial velocities are not assigned. Choose 1 in case you are processing a restart file)

`> Insert the number of CPU: `

**4**

`----------------------------------------`
***

### Check generated input files
If everything proceeds smoothly, you should find the following files in your directory:
* `fort.15`: This file contains information regarding the number and type of molecules assigned to each CPU. Please, have a look to the difference with the same file generated for a mono-component system.
* `fort.20`: This is a courtesy copy of the original input file.
* `fort.20+1` to `fort.20+N`: For this example, these files would be named `fort.21`, `fort.22`, `fort.23`, and `fort.24`, respectively. They contain the coordinates of molecules split according to the chosen number of CPUs.
