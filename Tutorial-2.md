In this tutorial, we will cover intracellular ODE solving - allowing for the simulation of chemical and gene dynamics inside cells. 

### Tutorial 2a: simple gene expression

In this tutorial, let's look at simple expression of a single gene at a constant rate. Let's open [Examples/Tutorial_2/Tutorial_2a.py](https://github.com/HaseloffLab/CellModeller/blob/master/Examples/Tutorial_2/Tutorial_2a.py), and let's run this model in the GUI.

We have now imported a simple integrator into this model: `from CellModeller.Integration.CLEulerIntegrator import CLEulerIntegrator`, the CLEulerIntegrator. This module deals with ODE solving inside cells. 

Inside `setup`, we now have to initialize this module, and link it to the simulator:
<pre><code>integ = CLEulerIntegrator(sim, 1, max_cells)
...
sim.init(biophys, regul, None, integ)</pre></code>


### Tutorial 2b: simple oscillations

[Guantes and Poyatos PLoS Comput Biol. 2006 Mar; 2(3)]