### Introduction.
This section explains how to generate input for 4 CPUs using a standard coordinate input file named `fort.5`. The system under consideration consists of **100 molecules**, with each molecule being a linear chain comprising **200 bonded particles**. Please, note that run settings and model parameters are defined in standard `fort.1` and `fort.3`.

### Preliminar Operation.
As first, take note of system composition you are considering. The following information, you can find in the `system.info`, are needed:
* Total number of particles composing the system.
* Total number of molecules (in our case is the 100 molecules).
* Number of particles composing a single molecule (in our case is 200 particles).
* Number of CPUs we need (in this example we will use 4).