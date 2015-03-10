CellModeller is organised into 4 main parts (or modules):

[[ https://github.com/HaseloffLab/CellModeller4_private/blob/master/Doc/modules.png | height = 400px ]]  

These modules are contained within a `Simulator` object. Creating a model consists of initialising this Simulator with the required models and appropriate parameters, as well as initial conditions. The model is just python code that defines several functions that determine how the simulation is updated:  

1. `setup(sim)`  

2. `init(cell)`  

3. `update()`  

Optional functions that can be defined are:  

4. `divide(p, d1, d2)`  

