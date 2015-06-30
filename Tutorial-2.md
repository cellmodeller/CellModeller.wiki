In this tutorial, we will cover intracellular ODE solving - allowing for the simulation of chemical and gene dynamics inside cells. 

### Tutorial 2a: simple gene expression

In this tutorial, let's look at simple expression of a single gene at a constant rate. Let's open [Examples/Tutorial_2/Tutorial_2a.py](https://github.com/HaseloffLab/CellModeller/blob/master/Examples/Tutorial_2/Tutorial_2a.py), and let's run this model in the GUI.

We have now imported a simple integrator into this model: `from CellModeller.Integration.CLEulerIntegrator import CLEulerIntegrator`, the CLEulerIntegrator. This module deals with ODE solving inside cells. 

Inside `setup`, we now have to initialize this module, and link it to the simulator:
<pre><code>integ = CLEulerIntegrator(sim, 1, max_cells)
...
sim.init(biophys, regul, None, integ)</pre></code>

The integrator must be initialized with the 3 arguments: firstly the simulator object, `sim` in order to connect the module to the simulator, then the number of chemical species being simulated, in this case 1, and the maximum number of cells. Note that the `max_cells` is also passed into the biophysics module too.

The actual ODEs are specified in the `specRateCL()` function. Note that this code is passed into an OpenCL file which is compiled at runtime, and thus is actually written in C and not in python (hence you must use semicolons ; on each line). Let's look at the equations:

<pre><code>const float k1 = 2.f;
float x0 = species[0];
rates[0] = k1;</pre></code>

So, we have a very simple system here. We have one species, x0, produced inside every cell at a rate of 2. Without degradation, dilution balances this production rate to establish an equilibrium based on the effective growth rate. 


### Tutorial 2b: simple oscillations

[Guantes and Poyatos PLoS Comput Biol. 2006 Mar; 2(3)]