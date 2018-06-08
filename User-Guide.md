### Running the GUI

The installer 
(<a href="https://github.com/HaseloffLab/CellModeller/releases/download/4.1.0/InstallCellModeller-4.1.0-OSX.tgz">OSX</a>, 
<a href="https://github.com/HaseloffLab/CellModeller/releases/download/4.1.0/InstallCellModeller-4.1.0-Linux64.tgz">Linux</a>)
creates script to run the CellModeller user interface in Terminal via the command:  

<pre><code>$ cmgui
</code></pre>

This should open a window like this: 
![GUI](https://github.com/HaseloffLab/CellModeller/blob/gh-pages/OtherImages/cmgui.png)
There are 5 buttons here:<br>
_Load Model_ - this will load a file dialog where you can select models to run.<br>
_Load Pickle_ - Pickles are how a simulation saves data (more details below). This will load a simulation from a saved state.<br>
_Reset Simulation_ - This will reset the simulation to the starting point. Note that if the model file was changed, these changes will be picked up by CellModeller, making it easier to tweak models on the fly.<br>
_Run_ - Click this to get the simulation started. <br>
_Save Pickle_ - This toggles whether the simulation is saving data or not.

You can now load and run models from the GUI, for a guide please see 
<a href="https://github.com/HaseloffLab/CellModeller/wiki/Tutorials">tutorials</a> 
(also in ~/cellmodeller/Examples).

You can also run a specific model from the command line like this:

<pre><code>$ cmgui Examples/Tutorial_1/Tutorial_1a.py
</code></pre>

Once in a model, pressing _Shift_ and clicking on a cell will select it and display its properties.

### OpenCL settings

When you load a model, CellModeller will ask you which OpenCL platform and device you want to use. Most users will have one platform (e.g. "Apple"), but you might have multiple devices (e.g. CPU and GPU). More details can be found in [[OpenCL configuration]].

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

<pre><code>$ cmpython Scripts/batch.py Examples/ex1_simpleGrowth.py
</code></pre>

Although your model file might create display renderers, when run without the GUI these are not
called - so you won't see any graphical output, and the computational cost of rendering is removed.
There are variants on this script for running sequences of simulations, e.g. scanning parameters. Have a look in ~/cellmodeller/Scripts.

### Saving and loading data

#### Saving data
By default CellModeller will save simulation data in ~/cellmodeller/data. Each time you run a simulation (either in the GUI or directly via python) a new directory is created with the model name and data/time of the run. The directory will also contain a file with the model in it, for reference. Periodically the state of the simulation is saved here in a [pickle](https://docs.python.org/2/library/pickle.html) file. The pickle will save the all of the details of the cells and signals, as well as the simulation parameters.

In the model specification you can choose how often (if at all) to save data, e.g.

<pre><code>def setup(sim):
    # Set up your model here
    # ...

    # Specify how often to save data
    sim.pickleSteps = 10
</code></pre>

specifies to save every 10th simulation step. Beware that data can take up a lot of disk space - we are looking into more efficient ways to store this.

#### Loading data
##### User interface
In the GUI you can load any saved pickle file by clicking the "Load pickle file" button. Each pickle also contains the model that generated it, so you can now continue to simulate by pressing the "Run" button. Note that this means that you cannot change the model parameters when it is loaded from a pickle. 

##### Python
Outside of the GUI you can also load saved pickle files and analyse or visualise the state of the simulation. [Scripts/Draw2DPDF.py](https://github.com/HaseloffLab/CellModeller/tree/master/Scripts/Draw2DPDF.py) loads a pickle in this way and uses the data to generate a PDF figure. We hope to create a utility module to contain many of these common script functions, and many more useful scripts will be added soon.

### Creating figures and videos
#### PDF
To generate PDFs you will need to install the reportlab package:

<pre><code>$ conda install -n cellmodeller reportlab
</code></pre>

The saved pickle files mentioned above can be used to create high quality PDF figures
(see [here](https://github.com/HaseloffLab/CellModeller/raw/gh-pages/OtherImages/examplefig.pdf) 
for an example)
using 
[Scripts/Draw2DPDF.py](https://github.com/HaseloffLab/CellModeller/tree/master/Scripts/Draw2DPDF.py) 
as follows:

<pre><code>$ cmpython Scripts/Draw2DPDF.py &lt;data file&gt;.pickle
</code></pre>

where <data file>.pickle is the path to your saved data. You can also create figures from a set of pickles, in particular all the files saved from a given simulation (~/cellmodeller/data) like this:

<pre><code>$ cmpython Scripts/Draw2DPDF.py ~/cellmodeller/data/&lt;dir name&gt;/*.pickle
</code></pre>

where &lt;dir name&gt; is the directory name of your simulation run.

To frame your simulations properly you might need to change the <code>world</code> size in Draw2DPDF.py - this specifies the page size in simulation units (usually microns). By default it is setup to frame your cells to fill the page. You can change this by editing:

<pre><code>(w,h) = pdf.computeBox()</code></pre>

to specify you desired framing, e.g.:

<pre><code>(w,h) = (200,200)</code></pre>

specifies a fixed size of 200x200 units.

#### Video
We generate video using [ffmpeg](https://www.ffmpeg.org) to process image sequences based on the PDFs generated by Draw2DPDF.py. You will need to install ffmpeg:

<pre><code>$ conda install -n cellmodeller ffmpeg
</code></pre>

Here is an example 1080p video generated from each step of a simulation:

[![alt text][2]][1]
Click image to view [video](https://www.youtube.com/embed/6fgO-Qz_vZw).
  [1]: https://www.youtube.com/embed/6fgO-Qz_vZw
  [2]: https://github.com/HaseloffLab/CellModeller4/blob/gh-pages/OtherImages/colors_sm.jpg]

You will probably want to set the frame size to some fixed values as mentioned above. You can then run [Scripts/video.sh](https://github.com/HaseloffLab/CellModeller/tree/master/Scripts/video.sh) like this:

<pre><code>$ cd &lt;image dir&gt;
$ ~/cellmodeller/Scripts/video.sh &lt;output&gt;.mp4
</code></pre>

This script uses [ImageMagick](http://www.imagemagick.org) to convert PDFs to high resolution images via [Ghostscript](http://www.ghostscript.com) and then [ffmpeg](https://www.ffmpeg.org) to generate a video file. You'll need to install these tools, the easiest way on Mac OSX is via [Homebrew](http://brew.sh), on Linux use your package manager (e.g. synaptic).