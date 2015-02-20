# Content
* Example 1: simple cell growth 
* Example 2: simple gene expression dynamic 
* Example 3: expression of a signalling genes  in a chamber
* Example 4: cell-cell communication in a chamber
... other possible examples
-nutrient depletion
-adhesion (wait for AK)
-segmentation (to discuss if there is a simple way to run discrete and continuous simulation separately)

## Example 1: simple cell growth
**1. Specify python path and open GUI**
<br>...In CellModeller 'build/lib.linux-x86_64-2.7/' folder enter in command line: PYTHONPATH=. python CellModeller/GUI/prototypePyGL.py <br />
<br> ...see: GUI open up with empty space <br />
**2. Load and run example1 model from GUI**
<br> ... click on GUI: 'Load', go to 'TestModels' folder inside CellModeller main folder. <br />
<br> ... click on GUI: select and open 'ex1_simpleGrowth.py' <br />
<br> ... see: a rod shape in the middle of the GUI empty space. This rod represents your initial cell. <br />
<br> ... click on GUI: 'Run' <br />
<br> ... see in command line: line-by-line printed out simulation result. For each line, the three columns are time point in the simulation, the total number of cells, and the total number of contacts between cells.<br />
<br> ... see in GUI: your cell(s) grows and divide into a colony. Note that you have to to hover your mouse  cursor above the GUI to see the updated simulation result. <br />
**3. Learn about the structure of a simple model.**
<br> ... close the GUI to stop the simulation <br />
<br> ... open 'ex1_simpleGrowth.py' in a text editor. Here we use gedit <br />
<br> ... see: you should see the python code inside 'ex1_simpleGrowth.py'. The code can be divided into the following components: <br />
<br> ...... a) Package import: the first several lines on the top are for importing relevant python packages for the simulation. We will explain how these packages work later. <br />
<br> ...... b) Global variables: you will only see - 'max_cells' which specifies the maximal number of simulated cells. <br />
<br> ...... c) 'setup(sim)': this part is to setup basic model parameters. For now,  we will just look at the part that says 'sim.addCell' which would allow you specify the initial numbers of cell types and their locations. Right now, should see a single line says 'sim.addCell(cellType=0, pos = (0,0,0))'. This means the model will start with only one cell of type 0 at the position (0,0,0). <br />
<br> ...... d) 'init(cell)': this part specifies the size of initial cell(s) and cell growth rates. You should see two lines of codes here  <br />
<br>          cell.targetVol = 2.5 + random.uniform(0.0,0.5) <br />
<br>      ...says that initial cells should have average size = 2.5 with variability uniformly distributed from 0 to 0.5 <br />
       <br>    cell.growthRate = 2.0  <br />
     <br>  ...says that cells should grow at the rate 2.0 <br />
<br> ...... e) 'numSignals()': this part specifies cell-cell signalling. We don't have this implemented in our simple cell growth simulation so this part is left empty.  --what to this actually do? <br />
<br> ...... f) 'numSpecies()': this part specifies intracellular gene network. We don't have this implemented in our simple cell growth simulation so this part is left empty. --what to this actually do? <br />
<br> ...... g) 'update(cells)': This part iterates through each cell and flag cells that reach target size for division. It also handles color representation of each cell types displayed in the GUI. <br />
<br> ...... h) 'divide(parent, d1, d2)': This part specifies the target cell size that would trigger cell division. --why there are two separated specification for d1 and d2?? --  You should see:<br />
      <br>    d1.targetVol = 2.5 + random.uniform(0.0,0.5) <br />
      <br>   d2.targetVol = 2.5 + random.uniform(0.0,0.5) <br />
      <br>  ... says that the averaged target size = 2.5 with variability uniformly distributed from 0 to 0.5 <br />
**4. Experiment on different variants of the simple model through the following exercises:**
<br> ... a) Simulate 2D growth pattern starting from two cells of different types <br />
<br> ...... To do this, go to 'sim.addCell' part of 'setup(sim)' section. Change 'sim.addCell(cellType=0, pos = (0,0,0))' to <br />
   <br>         sim.addCell(cellType=0, pos = (-10,0,0)) <br />
  <br>          sim.addCell(cellType=1, pos = (10,0,0)) <br />
   <br>       ...this will initiate the model with two different cell types located at (-10,0,0) and (10,0,0). <br />
   <br>       ...save as 'ex1a_simpleGrowth2Types.py', start GUI, load and run <br />
<br> .... b) Simulate 2D growth pattern with spherical cell <br />
<br> ....... To do this, go to 'divide(parent, d1, d2)' part and change the target average cell size (i.e length) from 2.5 to a smaller number, say, 1. Save as 'ex1b_simpleGrowthRoundCell.py', start GUI, load and run <br />


## Example 2: simple gene expression dynamic 
**0. Instruction note.** The model we will use in this example is 'ex2_constGene.py' which is available in TestModels folder. However, we will show you how to create this file by modifying from the first example (ex1_simpleGrowth.py) and introduce you along the way to additional CellModeller functionalities from what you learn in the first example. 

**1. Import an integrator for solving differential equations of chemical species inside the cell.** 
... Open 'ex1_simpleGrowth.py' in text editor, save as 'ex2_constGene.py'
... In python import package section, add:
               from CellModeller.Integration.CLEulerIntegrator import CLEulerIntegrator
    ...This integrator package will enable us to solve differential equations of chemical species inside the cell. 
**2. Add the integrator to simulation setup** 
... Under 'setup(sim)' beneath 'biophys', add:    
               integ = CLEulerIntegrator(sim, 1, max_cells)
    ...This will set up the parameter used by the integrator. "1" indicates that there is one species to simulate. 
.... Under 'setup(sim)' inside 'sim.init', change from 
               sim.init(biophys, regul, None, None)
    ...to
               sim.init(biophys, regul, None, integ)
    ...This will include the integrator into your simulation 
**3. Specify initial concentration of chemical species**
... Under 'init(cell)', add:
               cell.species[:] = [0]
     ...This specifies that the model simulates one chemical species inside the cell with initial concentration = 0.
**4.  Specify differential equations for the dynamic of chemical species.**
... Add an new function: 
               def specRateCL():
... Under 'specRateCL()', add the following specification of differential equation
     return 
    const float k1 = 1.f;
    float x0 = species[0];
    rates[0] = k1;
    
    ... This text specifies that there will be one chemical species in the cell called x0 being constitutively produced at rate k1 = 1
**5. Specify the display of cell color**
... Under 'update(cells)', change from 
        cell.color = [cell.cellType*0.6+0.1, 1.0-cell.cellType*0.6, 0.3]
    ...to
         cell.color = [0.1+cell.species[0]/20.0, 0.1, 0.1]
   ... The variable 'cell.color' has three tuple specifying the color of an individual display cell as the mix of red, green and blue, respectively. In ex1, we display cell color by the index of cell type. That color specification simply makes sure that different cell types have different colors. Here, we instead specify cell color according to the level of chemical species inside the cell. Higher level of x0 (cell.species[0]) maps to higher red tone of the cells. 
**6. Save, open GUI (see example 1), load and run**
... you should see a growing colony starting from a black cell which gradually turns red over time. 
**7. Experiment on different variants of the model through the following exercises.**
... a) dilution through cell division
...... To do this, try changing initial concentration of x0 to 10 and production rate to 0. Save as 'ex2a_dilution.py'. Run this model to see red color gets diluted out as the colony grows. 
... b) de-repression through dilution
...... Here we will have two species, x0 and x1. x0 represses the expression of x1. x0 starts with concentration 10 and is diluted out over time without addition production. x1 starts with concentration 0
......To do this,
......... In setup(sim),  change in put of CLEulerIntegrator to 2 as we will have two species now. 
......... In init(cell), set cell.species[:] = [10, 0] , i.e., x0 = 10 and x1 = 0
......... In specRateCL() have
        return '''
        const float k1 = 0.f;
        const float k2 = 1.f; 
        const float k3 = 2.f;
        float x0 = species[0];
        float x1 = species[1];
        rates[0] = k1;
        rates[1] = k2*k3*k3/(k3*k3 + x0*x0);
   
        '''
     ... Run this model to see red color gets diluted out and green color increases as the colony grows.


##Example 3: expression of a signalling genes in a chamber
**0. Instruction note.** The model we will use in this example is 'ex3_simpleSignal.py' which is available in TestModels folder. However, we will show you how to create this file yourself by modifying from the second example (ex2_constGene.py) and introduce you along the way to additional CellModeller functionalities from what you learn in the second example.
**1. Import a (new) integrator and diffusion grid for solving PDE of chemical species inside the cell and extracellular signalling.** 
... Open 'ex2_constGene.py' in text editor, save as 'ex3_simpleSignal.py'
... In python import package section, add:
             from CellModeller.Integration.CLCrankNicIntegrator import CLCrankNicIntegrator 
             from CellModeller.Signalling.GridDiffusion import GridDiffusion 
    ...You may remove the line importing 'CLEulerIntegrator' as 'CLCrankNicIntegrator' can handle the dynamic of both intracellular species and extracellular diffusion.
**2. Define diffusion grid**
... In global variable section, add:
             grid_size = (4, 4, 4) # grid size
             grid_dim = (64, 8, 12) # dimension of diffusion space, unit = number of grid
             grid_orig = (-128, -14, -8) # where to place the diffusion space onto simulation space
    ...These three variables will later be used for specifying the space we simulate the diffusion of extracellular signalling. 
**3. Add integrator, diffusion grid and diffusion renderer to simulation setup**
... Under 'setup(sim)', add signal and integrator object:
        sig = GridDiffusion(sim, 1, grid_dim, grid_size, grid_orig, [10.0])
        integ = CLCrankNicIntegrator(sim, 1, 5, max_cells, sig, boundcond='reflect')
    ... You should also remove the line: integ = CLEulerIntegrator(sim, 5, max_cells), as we now replace Euler integrator with CrankNic integrator
.... Under 'setup(sim)' inside 'sim.init', change from 
               sim.init(biophys, regul, None, None)
    ...to
               sim.init(biophys, regul, sig, integ)
    ...This will include the integrator and sig into your simulation
.... Under 'setup(sim)', add

               sigrend = Renderers.GLGridRenderer(sig, integ)
               sim.addRenderer(sigrend)
     ...This will enable the GUI to display diffusing signal
**4. Specify initial concentration of extracellular signalling molecule**
... Under 'initial(cell)', add:
              cell.signals[:] = [0]
     ...This specifies that the model simulates one extracellular signalling molecule with initial concentration = 0.
**5.  Specify differential equations for the dynamics of intracellular chemical species.**
... Under 'specRateCL()', change specification of differential equations to
    return '''
    const float D1 = 0.1f;
    const float k1 = 0.1f;
    float x0 = species[0];
    float x0_sig = signals[0];
    rates[0] = k1 + D1*(x0_sig-x0)*area/gridVolume;
    '''
  ... this text is similar to that of ex2 with addition of D1 (diffusion constant) and x0_sig (x0 concentration outside the cell).  In this example, x0 is produced inside the cell at rate k1 = 1; x0 can diffuse out of the cell and become x0_sig while x0_sig can diffuse into the cell and become x0. 
**6.  Specify differential equations for the dynamics of extracellular signalling molecules.**
... Add an new function: 
               def specRateCL():
... Under 'sigRateCL()', add the following specification of differential equations
    return '''
    const float D1=0.1f;
    float x0 = species[0];
    float x0_sig = signals[0];
    rates[0] = -D1*(x0_sig-x0)*area/gridVolume;
    '''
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
0. Instruction note/Model overview. The model we will use in this example is 'ex4_simpleCellCellSignaling.py' which is available in TestModels folder. However, we will show you how to create this file yourself by modifying from the third example (ex3_simpleSignal.py). There won't be any new functionality introduced here but we will show how to build upon ex3 a slightly more complicated multicellular behavior. For this example we will start the simulation with two cells of different types in the same chamber like in ex3. Cell type-0 expresses RFP and a signalling molecule x0 constitutively. Cell type-1 has GFP gene inducible by x0.  
1. Add the first two cells
... Under 'setup(sim)' , change the part we add cells to:
     sim.addCell(cellType=0, pos=(-10.0,0,0))  
     sim.addCell(cellType=1, pos=(10.0,0,0)) 
2. Specify initial concentration of chemical species
... Under 'init(cell)', change the initial value of cell.species[:] to [0, 0, 0] . This is because we will have three intracellular chemical species x0, RFP and GFP
3. Specify differential equations for the dynamics of intracellular chemical species.
... Under 'specRateCL()', change to
    return '''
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
    '''
   ... Note that here we use if/else as we need to specify differential equations for the two cell type differently.  There are three intracellular chemical species we simulate here: x0, RFP and GFP.  x0 diffuse in/out of both cell types but is only produced in cell type-0. RFP is constitutively produced for cell type alone; GFP can be induced by x0 to expressed from cell type-1. 
5. Specify the displayed of cell color
... Under 'update(cells)', change 'cell.color' to 
        cell.color = [0.1+cell.species[1]/20.0, 0.1+cell.species[2]/20.0, 0.1]
       ...Here we display cell colors according to their levels of RFP and GFP instead of their x0 level. 
6. Save, open GUI, load and run
... Now you should see in the chamber a growling red colony on the left and black colony on the right. The red colony secretes red signal which gradually turn cells on the left side of the black colony into gree.  