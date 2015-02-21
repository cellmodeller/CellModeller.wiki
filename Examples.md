# Content
* [Example 1: simple cell growth](https://github.com/HaseloffLab/CellModeller4/wiki/Example-1:-Simple-cell-growth)
* [Example 2: simple gene expression dynamics](https://github.com/HaseloffLab/CellModeller4/wiki/Example-2:-Simple-gene-expression-dynamics)
* Example 3: expression of a signalling genes  in a chamber
* Example 4: cell-cell communication in a chamber

... other possible examples to be included
* nutrient depletion
* adhesion (wait for AK)
* segmentation (to discuss if there is a simple way to run discrete and continuous simulation separately)





##Example 3: expression of a signalling genes in a chamber

**0. Instruction note.** The model we will use in this example is 'ex3_simpleSignal.py' which is available in TestModels folder. However, we will show you how to create this file yourself by modifying from the second example (ex2_constGene.py) and introduce you along the way to additional CellModeller functionalities from what you learn in the second example.

**1. Import a (new) integrator and diffusion grid for solving PDE of chemical species inside the cell and extracellular signalling.** 

... Open 'ex2_constGene.py' in text editor, save as 'ex3_simpleSignal.py'

... In python import package section, add:

    from CellModeller.Integration.CLCrankNicIntegrator import CLCrankNicIntegrator 

    from CellModeller.Signalling.GridDiffusion import GridDiffusion 

......You may remove the line importing 'CLEulerIntegrator' as 'CLCrankNicIntegrator' can handle the dynamic of both intracellular species and extracellular diffusion.

**2. Define diffusion grid**

... In global variable section, add:

             grid_size = (4, 4, 4) #grid size
             grid_dim = (64, 8, 12) #dimension of diffusion space, unit = number of grid
             grid_orig = (-128, -14, -8) #where to place the diffusion space onto simulation space

......These three variables will later be used for specifying the space we simulate the diffusion of extracellular signalling. 

**3. Add integrator, diffusion grid and diffusion renderer to simulation setup**

... Under 'setup(sim)', add signal and integrator object:

    sig = GridDiffusion(sim, 1, grid_dim, grid_size, grid_orig, [10.0])
    integ = CLCrankNicIntegrator(sim, 1, 5, max_cells, sig, boundcond='reflect')

...... You should also remove the line: integ = CLEulerIntegrator(sim, 5, max_cells), as we now replace Euler integrator with CrankNic integrator

.... Under 'setup(sim)' inside 'sim.init', change from 

    sim.init(biophys, regul, None, None)

......to

    sim.init(biophys, regul, sig, integ)

......This will include the integrator and sig into your simulation

.... Under 'setup(sim)', add

    sigrend = Renderers.GLGridRenderer(sig, integ)
    sim.addRenderer(sigrend)

......This will enable the GUI to display diffusing signal

**4. Specify initial concentration of extracellular signalling molecule**

... Under 'initial(cell)', add:

    cell.signals[:] = [0]

......This specifies that the model simulates one extracellular signalling molecule with initial concentration = 0.

**5.  Specify differential equations for the dynamics of intracellular chemical species.**

... Under 'specRateCL()', change specification of differential equations to

    '''return 
    const float D1 = 0.1f;
    const float k1 = 0.1f;
    float x0 = species[0];
    float x0_sig = signals[0];
    rates[0] = k1 + D1*(x0_sig-x0)*area/gridVolume;'''
    
...... this text is similar to that of ex2 with addition of D1 (diffusion constant) and x0_sig (x0 concentration outside the cell).  In this example, x0 is produced inside the cell at rate k1 = 1; x0 can diffuse out of the cell and become x0_sig while x0_sig can diffuse into the cell and become x0. 

**6.  Specify differential equations for the dynamics of extracellular signalling molecules.**

... Add an new function: 

    def specRateCL():

... Under 'sigRateCL()', add the following specification of differential equations

    '''
    return 
    const float D1=0.1f;
    float x0 = species[0];
    float x0_sig = signals[0];
    rates[0] = -D1*(x0_sig-x0)*area/gridVolume;'''
    
... This text says that the level of extracellular signal x0_sig increases at the rate depends on the difference between x0 inside the cell (diffusion out) and x0_sig outside the cell (diffusing in).  

**7. Save, open GUI (see example 1), load and run**

... you should see a growing colony starting from a black cell which gradually turns red over time while the region around the cells also gradually turns red. The dark grey band in the middle of the window represent the grid area we simulate diffusion. Thus, you won't see red region diffuse out of this dark grey band.  You should also notice that the colony can extend outside the dark grey region. This is because we have not set the boundary of the growth chamber yet. 

**8. Define the boundary of the growth chamber**

... Under 'setup(sim)', add the boundary of colony growth:

    biophys.addPlane((0,-16,0), (0,1,0), 1)

    biophys.addPlane((0,16,0), (0,-1,0), 1)

...'addPlane' takes three input variable specifying 1) location, 2) direction, 3) stiffness.  Here we add two planes at location (0,-16,0) and (0, 16,0).  The normal vectors of these planes are (0, 1, 0) and (0, -1, 0). These location and direct will limit the colony to only grow inside the simulated diffusion area.The stiffness of both plane is 1 which mean cell cannot push/penetrate the planes.  

**9. Save, open GUI (see example 1), load and run**

... Now you should see cells growing only side the boundary of the simulated diffusion area (dark grey area). 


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