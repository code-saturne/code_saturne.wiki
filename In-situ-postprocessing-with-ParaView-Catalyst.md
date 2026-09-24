code_saturne can generate postprocessing output directly with [ParaView Catalyst](https://kitware.github.io/paraview-catalyst/), provided support for this tool is specified at build time (see installation documentation).

## Basic principles
To define in-situ postprocessing output, the following steps are required:
* produce an initial output using a post-hoc output format (EnSight, MED, or CGNS)
* define your visualization in ParaView
* export a catalyst Python script from ParaView
  - modify that script if necessary or desired
* copy the script to a case's DATA directory
* define an output writer using the "catalyst" format (or change the format of an existing one)
* run the computation

## Detailed steps

A complete documentation section is available in the user guide, also directly accessible from the following
[source page](https://github.com/code-saturne/code_saturne/blob/master/doc/doxygen/user_guide/ug_catalyst.md).

In summary, the following simple steps are necessary: 

1. Under ParaView, after loading the input file, it is recommended to rename the input node in the pipeline, to use the name that will be chosen for the catalyst output writer.

2. Under ParaView, use Extractors to define data or images to extract.

3. Under ParaView, use File -> Save Catalyst State to generate a Python co-processing script.

4. Copy or move the exported script to the case's DATA directory.

5. In code_saturne, define a writer with a name matching the ParaView input's name, and associate the same meshes as were associated with the writer used for initial output.

Remarks:

* If the script fails due to unknown attributes in the Python script, it is probably due to the fact that plugins were loaded when generating the script, and are not loaded in the Catalyst install
  - In most cases (if the plugins were only loaded, not used in the visualization pipeline), the lines causing the    error may simply be removed from the script.
  - An alternative is to force the loading of the scripts using `PV_PLUGIN_PATH`. Setting that path to the ParaView install's library path will load all plugins (using more memory but avoiding this type of issue).



