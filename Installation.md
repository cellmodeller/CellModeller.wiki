### Easy
The easiest way to install CellModeller is to download the
[latest installer](https://github.com/HaseloffLab/CellModeller/releases), and then:

1. Unpack the archive InstallCellModeller-\<version\>-\<OS\>.tgz (double click on Mac OSX).

2. Run the InstallCellModeller script inside the unpacked folder (double click on Mac OSX).


This is the best option if you are new to Python programming or just want to try out CellModeller.
If you want to integrate CellModeller into your existing Python environment, then you probably want to install manually:

### Custom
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