**Configuring OpenCL**

CellModeller uses on GPU acceleration to improve simulation efficiency, and your OpenCL settings need to be set the first time you run a simulation.

The first time you open the GUI, via a `cmgui` command on the terminal, open a model by clicking the 'Load Model' button and select a model (eg. 'Examples/ex1_simpleGrowth.py') from your cellmodeller folder. Then, look at the terminal window again, which will list the platform and device options.

It should say something like: 
<pre><code>Select device from list
press 0 for pyopencl.Device 'Intel(R) Core(TM) i7-3840QM CPU @ 2.80GHz' on 'Apple' at 0xffffffff
press 1 for pyopencl.Device 'GeForce GT 650M' on 'Apple' at 0x1022600
</code></pre>

Then, input the appropriate number for the appropriate device into the terminal. Your settings will be saved to the configuration file in the your cellmodeller: 
<pre><code>CMconfig.cfg
</code></pre>

If you find that your selection doesn't work with the option you chose, the easiest way to change it is by deleting the file and running a model again to setup the settings.

**Driver problems**

There are some known issues with OpenCL and OSX drivers for certain graphics cards included with older Macbook Pro versions. Try updating your version of OSX if you get an OpenCL error. If this doesn't help, you'll have to choose a different device.

