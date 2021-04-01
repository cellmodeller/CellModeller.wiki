## Python package  
CellModeller is basically a python package (CellModeller), and some scripts that run simulations - e.g. the GUI application. 
 
#### Anaconda/Miniconda

We recommend using Anaconda or another environment management system. If you already have Conda (Anaconda, Miniconda, or some other flavour) then you can do:

    # Create a conda environment
    conda create -n cellmodeller
    # Activate it
    conda activate cellmodeller

#### Source

Download or clone the source code:

    git clone git@github.com:HaseloffLab/CellModeller.git  

Then install:  

    cd CellModeller
    pip install -e .

## User setup  
CellModeller stores data in a folder at $HOME/cellmodeller/data, so you will need to create this folder:
 
    mkdir -p ~/cellmodeller/data

## Running CellModeller
After activating your environment, you can run the GUI as:

    python CellModeller/Scripts/CellModellerGUI.py