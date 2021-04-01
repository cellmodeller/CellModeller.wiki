## Python package  
CellModeller is basically a python package (CellModeller), and some scripts that run simulations - e.g. the GUI application. 
 
#### Anaconda/Miniconda

The installer installs assumes that you have installed the Anaconda Python environment. It then creates an _environment_ and  installs the CellModeller python package into it. If you already have Conda (Anaconda, Miniconda, or some other flavour) then you can do:

    # Create a conda environment
    conda create -n cellmodeller
    # Install CellModeller and dependencies
    conda install -c trudge cellmodeller

#### Source

Download or clone the source code:

    git clone git@github.com:HaseloffLab/CellModeller.git  

Then install:  

    cd CellModeller
    python setup.py install  

Unfortunately some of the python packages required don't play well with setuptools/distutils, so you will have to install them manually. We highly recommend using [Conda](http://conda.pydata.org/miniconda.html) if possible because all dependencies are nicely handled.  

## User setup  
The CellModeller installer sets an environment variable CMPATH (=~/cellmodeller by default), which points to a user folder containing: 
 
    $CMPATH:
        - Scripts  
        - Examples  
        - Doc  
        ...

These folders are simply copied from the source distribution (CellModeller/). You will need to do this manually.

The install script also creates empty folders for user models and output data:  

    $CMPATH:  
        - Models  
        - data
        ...

You should also create these empty folders.


As a convenience, installation also creates a $CMPATH/bin and places bash scripts that launch scripts using the correct python. These can be found in the source code, Installers/cmgui and Installers/cmpython. Copy these files into the bin/ directory that you made.

It will be simple to write a script to do this setup once it is established as a good way to organise things.