CellModeller uses OpenCL via Andreas Kloekner's PyOpenCL package. You will need to install an OpenCL drivers and runtime. 

### Anaconda/Miniconda
We provide an installation script that works via Anaconda (or Miniconda). You first need to download and install the Anaconda distribution of python (<a href="http://www.anaconda.org">www.anaconda.org</a>), and then you can run the installer as follows.

### Installer (Anaconda/Miniconda)
Download the installer 
(<a href="https://github.com/HaseloffLab/CellModeller/releases/download/4.1.0/InstallCellModeller-4.1.0-OSX.tgz">OSX</a>, 
<a href="https://github.com/HaseloffLab/CellModeller/releases/download/4.1.0/InstallCellModeller-4.1.0-Linux64.tgz">Linux</a>),
double click to extract, and then double click InstallCellModeller (on Linux, run the
InstallCellModeller.sh script). 

You now have a python environment (called `cellmodeller`) for running CellModeller. To run CellModeller via the GUI, open Terminal and enter:  

<pre><code>$ cmgui
</code></pre>

You can also run other python scripts, for example to analyse data or generate figures using the shortcut:

<pre><code>$ cmpython
</code></pre>

<p>You can now load and run models, take a look at the 
<a href="https://github.com/HaseloffLab/CellModeller/wiki/User-Guide">user guide</a> 
and 
<a href="https://github.com/HaseloffLab/CellModeller/wiki/Examples">examples</a> 
(also in ~/cellmodeller/Examples).
</p>

### [[Custom installation]]

To manually install the CellModeller python package, or to see what the installer is doing click the link above.
