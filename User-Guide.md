### Running the GUI

The installer 
(<a href="https://github.com/HaseloffLab/CellModeller/releases/download/4.1.0/InstallCellModeller-4.1.0-OSX.tgz">OSX</a>, 
<a href="https://github.com/HaseloffLab/CellModeller/releases/download/4.1.0/InstallCellModeller-4.1.0-Linux64.tgz">Linux</a>)
creates script to run the CellModeller user interface via the command:  

<pre><code>$ cmgui
</code></pre>

<p>You can now load and run models, take a look at the 
<a href="https://github.com/HaseloffLab/CellModeller/wiki/Examples">examples</a> 
(also in ~/cellmodeller/Examples).
You can run a specific model from the command line e.g. like this:

<pre><code>$ cmgui Examples/ex1_simpleGrowth.py
</code></pre>

</p>

### Using the CellModeller python package 
The installer creates a shortcut to the Python interpreter inside the bundled Miniconda.
This is where the CellModeller python package is installed. So to run python code that imports
CellModeller modules you should use:

<pre><code>$ cmpython
</code></pre>

If you installed the python package manually ([[Custom installation]]) then you should obviously use the python that you installed into.
 
You can then write scripts that create and step simulations, check and analyse the state of simulations, load simulations from saved data files, or incorporate them into other python software.


### Running simulations in batch mode

The batch script (<a
href="https://github.com/HaseloffLab/CellModeller/blob/master/Scripts/batch.py">cellmodeller/Scripts/batch.py</a>)
is a simple example of creating and stepping a simulation in python, e.g.:

<pre><code>$ cmpython Scripts/batch.py ex1_simpleGrowth
</code></pre>

Although your model file might create display renderers, when run without the GUI these are not
called - so you won't see any graphical output, and the computational cost of rendering is removed.
There are variants on this script for running sequences of simulations, e.g. scanning parameters. Have a look in ~/cellmodeller/Scripts.

### Saving and loading data

#### Saving data
By default CellModeller will save simulation data in ~/cellmodeller/data. Each time you run a simulation (either in the GUI or directly via python) a new directory is created with the model name and data/time of the run. Periodically the state of the simulation is saved here in a [pickle](https://docs.python.org/2/library/pickle.html) file. In the model specification you can choose how often (if at all) to save data, e.g.

<pre><code>def setup(sim):
    # Set up your model here
    # ...

    # Specify how often to save data
    sim.pickleSteps = 10
</code></pre>

specifies to save every 10th simulation step. Beware that data can take up a lot of disk space - we are looking into more efficient ways to store this.

#### Loading data
##### User interface
In the GUI you can load any saved pickle file by clicking the "Load pickle file" button. Each pickle also contains the model that generated it, so you can now continue to simulate by pressing the "Run" button.

##### Python
Outside of the GUI you can also load saved pickle files and analyse or visualise the state of the simulation. [Scripts/Draw2DPDF.py](https://github.com/HaseloffLab/CellModeller/tree/master/Scripts/Draw2DPDF.py) loads a pickle in this way and uses the data to generate a PDF figure. We hope to create a utility module to contain many of these common script functions, and many more useful scripts will be added soon.

### Creating figures and videos
The saved pickle files mentioned above can be used to create high quality PDF figures using [Scripts/Draw2DPDF.py](https://github.com/HaseloffLab/CellModeller/tree/master/Scripts/Draw2DPDF.py) as follows:

<pre><code>$ cmpython Scripts/Draw2DPDF.py <data file>.pickle
</code></pre>

where <data file>.pickle is the path to your saved data. You can also create figures from a set of pickles, in particular all the files saved from a given simulation (~/cellmodeller/data) like this:

<pre><code>$ cmpython Scripts/Draw2DPDF.py ~/cellmodeller/data/&lt;dir name&gt;/.pickle
</code></pre>

where <dir name> is the directory name of your simulation run.
