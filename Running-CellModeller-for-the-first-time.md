**Configuring OpenCL**

The first time you run CellModeller, OpenCL will ask you to select a device for running the CellModeller through.

If you find that your selection doesn't work with the option you chose, the easiest way to change it is by deleting the file:
<pre><code>CMconfig.cfg
</code></pre>
in the cellmodeller directory.

**Driver problems**

There are some known issues with OpenCL and OSX drivers for certain graphics cards included with older Macbook Pro versions. Try updating your version of OSX if you get an OpenCL error. If this doesn't help, you'll have to choose a different device.

