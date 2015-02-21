# Content
* [Example 1: simple cell growth](https://github.com/HaseloffLab/CellModeller4/wiki/Example-1:-Simple-cell-growth)
* [Example 2: simple gene expression dynamics](https://github.com/HaseloffLab/CellModeller4/wiki/Example-2:-Simple-gene-expression-dynamics)
* [Example 3: expression of a signalling gene in a chamber](https://github.com/HaseloffLab/CellModeller4/wiki/Example-3:-expression-of-a-signalling-genes-in-a-chamber)
* Example 4: cell-cell communication in a chamber

... other possible examples to be included
* nutrient depletion
* adhesion (wait for AK)
* segmentation (to discuss if there is a simple way to run discrete and continuous simulation separately)






## Example 4: cell-cell communication in a chamber
**0. Instruction note/Model overview.** The model we will use in this example is 'ex4_simpleCellCellSignaling.py' which is available in TestModels folder. However, we will show you how to create this file yourself by modifying from the third example (ex3_simpleSignal.py). There won't be any new functionality introduced here but we will show how to build upon ex3 a slightly more complicated multicellular behavior. For this example we will start the simulation with two cells of different types in the same chamber like in ex3. Cell type-0 expresses RFP and a signalling molecule x0 constitutively. Cell type-1 has GFP gene inducible by x0.
  
**1. Add the first two cells**

... Under 'setup(sim)' , change the part we add cells to:

    sim.addCell(cellType=0, pos=(-10.0,0,0))  
    sim.addCell(cellType=1, pos=(10.0,0,0)) 

**2. Specify initial concentration of chemical species**

... Under 'init(cell)', change the initial value of cell.species[:] to [0, 0, 0] . This is because we will have three intracellular chemical species x0, RFP and GFP

**3. Specify differential equations for the dynamics of intracellular chemical species.**

... Under 'specRateCL()', change to

    return 
    const float D1 = 0.1f;
    const float k1 = 1.f;
    const float k2 = 1.f;
    const float k3 = 1.f;
    const float k4 = 5e-5;

    float x0 = species[0];
    float x0_sig = signals[0];

    float RFP = species[1];
    float GFP = species[2];
    
    if (cellType==0){
    rates[0] = k1 + D1*(x0_sig-x0)*area/gridVolume;
    rates[1] = k2;
    rates[2] = 0;

    } else {
    rates[0] = D1*(x0_sig-x0)*area/gridVolume;
    rates[1] = 0;
    rates[2] = k3*x0*x0/(k4 + x0*x0);
    }
    
...... Note that here we use if/else as we need to specify differential equations for the two cell type differently.  There are three intracellular chemical species we simulate here: x0, RFP and GFP.  x0 diffuse in/out of both cell types but is only produced in cell type-0. RFP is constitutively produced for cell type alone; GFP can be induced by x0 to expressed from cell type-1. 

**5. Specify the displayed of cell color**

... Under 'update(cells)', change 'cell.color' to 

    cell.color = [0.1+cell.species[1]/20.0, 0.1+cell.species[2]/20.0, 0.1]

...Here we display cell colors according to their levels of RFP and GFP instead of their x0 level. 

**6. Save, open GUI, load and run**

... Now you should see in the chamber a growling red colony on the left and black colony on the right. The red colony secretes red signal which gradually turn cells on the left side of the black colony into gree.  