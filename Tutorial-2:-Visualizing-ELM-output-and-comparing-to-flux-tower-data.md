For this tutorial, we'll utilize Jupyter-Lab to visualize ELM output. EXPAND THIS INFO.

# Step 1: Initialize communication with the Jupyter-Lab environment

Jupyter-Lab exists within the Docker container you've already set up, to use it you need to initialize the Jupyter-Lab environment within Docker. To do this, run the following code in a terminal window:

`docker run -p 8888:8888 -v elmdata:/home/jovyan/inputdata -v elmoutput:/home/jovyan/output fasstsimulation/fasst_simulation_tools:elmlab_3.3.2`



## Nice work!

Blahblahblah

Click [HERE](https://github.com/bamurphy5/Bridginggap_workshop_test/wiki/Tutorial-3:-Restarting-a-transient-ELM-run-and-changing-parameter-values) to progress to Tutorial 3.