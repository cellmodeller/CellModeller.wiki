**0. Instruction note.** 

The model in this example is 'ex3_simpleSignal.py' which is already available in Examples folder. However, we will show you how to create this file yourself by modifying from the second example (ex2_constGene.py) and introduce you along the way to additional CellModeller functionalities.

**1. Setup an integrator and diffusion grid for solving PDE of chemical species inside the cell and extracellular signalling.** 

1.1) Import integrator and diffusion grid packages. Specifically, in python import package section, add:

    from CellModeller.Integration.CLCrankNicIntegrator import CLCrankNicIntegrator 

    from CellModeller.Signalling.GridDiffusion import GridDiffusion 

You may remove the line importing 'CLEulerIntegrator' as 'CLCrankNicIntegrator' can handle the dynamic of both intracellular species and extracellular diffusion.

1.2) Define diffusion grid

In global variable section, add:

     grid_size = (4, 4, 4) #grid size
     grid_dim = (64, 8, 12) #dimension of diffusion space, unit = number of grid
     grid_orig = (-128, -14, -8) #where to place the diffusion space onto simulation space

These three variables will later be used for specifying the space we simulate the diffusion of extracellular signalling. 

1.3) Add integrator, diffusion grid and diffusion renderer to simulation setup.

Under 'setup(sim)', add signal object and change integrator object to the following:

    sig = GridDiffusion(sim, 1, grid_dim, grid_size, grid_orig, [10.0])
    integ = CLCrankNicIntegrator(sim, 1, 5, max_cells, sig, boundcond='reflect')

Include integrator and signaling objects to the simulator. Specifically, under 'setup(sim)', change 'sim.init' to the following: 

    sim.init(biophys, regul, sig, integ)

1.4) Add grid renderer so that we can visualise a diffusing signal. Specifically, under 'setup(sim)' add the following:

    sigrend = Renderers.GLGridRenderer(sig, integ)
    sim.addRenderer(sigrend)

**2. Setup the dynamics of intracellular reaction and extracellular reaction-diffusion. 

2.1) Specify initial condition:

For this example, we have one extracellular signalling molecule with initial concentration = 0. To setup, add the following under 'initial(cell)':
 
    cell.signals[:] = [0]


2.2) Specify differential equations for the dynamics of intracellular chemical species.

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
