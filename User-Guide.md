### Using the CellModeller python package 
The installer creates a shortcut to the Python interpreter inside the bundled Miniconda.
This is where the CellModeller python package is installed. So to run python code that imports
CellModeller modules you should use:

<pre><code>$ cmpython
</code></pre>

If you installed the python package manually ([[Custom installation]]) then you should obviously use the python that you installed into.
 
You can then write scripts that create and step simulations, check and analyse the state of simulations, load simulations from saved data files, or incorporate them into other python software.
Take a look at the batch script (<a
href="https://github.com/HaseloffLab/CellModeller/blob/master/Scripts/batch.py">cellmodeller/Scripts/batch.py</a>)
to see a simple example of creating and stepping a simulation.

Currently in progress, check back soon!

This is a simple guide to CellModeller:

[[An simple overview of the simulation|Simulation Overview]]

[[Running CellModeller for the first time]]

[[GUI interface]]

Running CellModeller without the GUI

Models

Output pickles


A technical overview of the simulation