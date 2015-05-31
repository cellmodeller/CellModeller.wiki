CellModeller is organised into 4 main parts (or modules):

[[ https://github.com/HaseloffLab/CellModeller4_private/blob/master/Doc/modules.png | height = 400px ]]  

These modules are contained within a `Simulator` object. Creating a model consists of initialising this Simulator with the required models and appropriate parameters, as well as initial conditions. The model is just python code that defines several functions that determine how the simulation is updated (see [Examples](https://github.com/HaseloffLab/CellModeller/blob/master/Examples/)):  

1. `setup(sim)`  

Initialise the components of the model, connect them to the Simulator, assign parameter values, and other set up such as how often to save data. This function is called once to initialise the Simulator object, when loading or restarting a model.

2. `init(cell)`  

Each time a new cell is created (by division or simply adding a cell) this function is called to initialise the state of the <code>cell</code>.

3. `update(cellstates)`  

The behaviour of cells is defined here - <code>cellstates</code> is a dictionary of CellState objects mapped to cell id. Here you can loop over cells and decide their properties (e.g. growth rate) according to their current state. This function gets called once per simulation step, and should update the CellStates to time t+delta_t.

4. `divide(p, d1, d2)`  

This optional function determines how daughter cells inherit their state from their parents, and gets called once per cell division. The arguments are:

* <code>p</code>, the parent CellState
* <code>d1</code>, daughter1 CellState
* <code>d2</code>, daughter2 CellState

You can set any of the properties of daughter cells here based on the parent state. The parent will no longer exist after this function is called. The default behaviour for most properties is that daughter cells inherit the same state as their parents. Notable exceptions are of course position, orientation etc. which reflect the positions of the new cells. 

The plasmid segregation example ([Examples/ex5_colonySector.py](https://github.com/HaseloffLab/CellModeller/blob/master/Examples/ex5_colonySector.py)) illustrates using this feature to determine inheritance of discrete plasmids.