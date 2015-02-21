**0. Instruction note.** The model we will use in this example is 'ex2_constGene.py' which is available in TestModels folder. However, we will show you how to create this file by modifying from the first example (ex1_simpleGrowth.py) and introduce you along the way to additional CellModeller functionalities from what you learn in the first example. 

**1. Import an integrator for solving differential equations of chemical species inside the cell.** 

... Open 'ex1_simpleGrowth.py' in text editor, save as 'ex2_constGene.py'

... In python import package section, add:

    from CellModeller.Integration.CLEulerIntegrator import CLEulerIntegrator

......This integrator package will enable us to solve differential equations of chemical species inside the cell. 

**2. Add the integrator to simulation setup** 

... Under 'setup(sim)' beneath 'biophys', add:    

     integ = CLEulerIntegrator(sim, 1, max_cells)

......This will set up the parameter used by the integrator. "1" indicates that there is one species to simulate. 

.... Under 'setup(sim)' inside 'sim.init', change from 

    sim.init(biophys, regul, None, None)

......to

    sim.init(biophys, regul, None, integ)

......This will include the integrator into your simulation 

**3. Specify initial concentration of chemical species**

... Under 'init(cell)', add:

    cell.species[:] = [0]

......This specifies that the model simulates one chemical species inside the cell with initial concentration = 0.

**4.  Specify differential equations for the dynamic of chemical species.**

... Add an new function: 

    def specRateCL():

... Under 'specRateCL()', add the following specification of differential equation

    '''return 
    const float k1 = 1.f;
    float x0 = species[0];
    rates[0] = k1;'''
    
...... This text specifies that there will be one chemical species in the cell called x0 being constitutively produced at rate k1 = 1

**5. Specify the display of cell color**

... Under 'update(cells)', change from 

    cell.color = [cell.cellType*0.6+0.1, 1.0-cell.cellType*0.6, 0.3]

......to

    cell.color = [0.1+cell.species[0]/20.0, 0.1, 0.1]

...... The variable 'cell.color' has three tuple specifying the color of an individual display cell as the mix of red, green and blue, respectively. In ex1, we display cell color by the index of cell type. That color specification simply makes sure that different cell types have different colors. Here, we instead specify cell color according to the level of chemical species inside the cell. Higher level of x0 (cell.species[0]) maps to higher red tone of the cells. 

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

        '''return 
        const float k1 = 0.f;
        const float k2 = 1.f; 
        const float k3 = 2.f;
        float x0 = species[0];
        float x1 = species[1];
        rates[0] = k1;
        rates[1] = k2*k3*k3/(k3*k3 + x0*x0);'''
   
        
...... Run this model to see red color gets diluted out and green color increases as the colony grows.
