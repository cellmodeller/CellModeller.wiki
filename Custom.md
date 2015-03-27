## Python package  
CellModeller is basically a python package (CellModeller), and some scripts that run simulations - e.g. the GUI application. 
 
#### Conda

The installer (above) installs a minimal [Conda](http://conda.pydata.org/miniconda.html) Python environment, and then installs the CellModeller python package into it. If you already have Conda (Anaconda, Miniconda, or some other flavour) then you can do:

    conda install -c https://conda.binstar.org/timrudge cellmodeller  

#### Source

Download or clone the source code:

    git clone git@github.com:HaseloffLab/CellModeller.git  

Then install:  

    cd CellModeller
    python setup.py install  

Unfortunately some of the python packages required don't play well with setuptools/distutils, so you will have to install them manually. We highly recommend using [Conda](http://conda.pydata.org/miniconda.html) if possible because all dependencies are nicely handled.  

## User setup  
The CellModeller installer sets and environment variable CMPATH (=~/cellmodeller by default), which contains folders: 
 
    $CMPATH:
        - Scripts  
        - Examples  
        - Doc  
        ...

These folders are simply copied from the source distribution. The install script also creates empty folders for user models and output data:  

    $CMPATH:  
        - Models  
        - data
        ...
