### Introduction.
This section explains how to generate input for 4 CPUs using a standard coordinate input file named `fort.5`. The system under consideration consists of **100 molecules**, with each molecule being a linear chain comprising **200 bonded particles**. Please, note that run settings and model parameters are defined in standard `fort.1` and `fort.3`.

### Preliminar Operation.
As first, take note of system composition you are considering. The following information, you can find in the `system.info`, are needed:
* Total number of particles composing the system.
* Total number of molecules (in our case is the 100 molecules).
* Number of particles composing a single molecule (in our case is 200 particles).
* Number of CPUs we need (in this example we will use 4).

### Make the input
Create a new folder named **4cpu_input** using the command `mkdir 4cpu_input`, and then copy the standard coordinate input file into this directory. To preserve the original coordinate file, rename **fort.5** to **fort.10** during the copy operation: `cp mono/fort.5 4cpu_input/fort.10`. Next, copy the _IOPC executable_ file into the same directory: `cp iopc 4cpu_input/`. Finally, navigate into the **4cpu_input** directory using the command `cd 4cpu_input`.

Once you're in the directory, execute iopc program and follow the instructions that appear on the screen. To execute iopc, type the command: `./iopc`.