For some purposes we might not necessarily need to run ELM simulations with the full AD spin-up, spin-up, and transient periods. We can also 'restart' an ELM simulation using saved spin-up output from a previous model run, and just simulate a new transient period. This is useful when testing changing parameter or surface file values to see how changes will impact current (transient) model output. 

# Step 1: Set up a new workspace volume

Make a new workspace volume named "elmwork" by running the following code in a terminal window (or you can directly create the volume in Docker Desktop following step 3 [here](https://github.com/bamurphy5/Bridginggap_workshop_test/wiki/Instructions-for-setting-up-ELM-Docker)).

`docker volume create elmwork`

# Step 2: Restart an ELM simulation to produce additional years of new transient data

To alleviate potential time constraints, we've completed ELM simulations in advance at each of the four FLUXNET sites with full AD and regular spin-up periods, and with transient periods extending to 2000. We'll complete this step of the tutorial using these pre-prepared files. When running an ELM simulation, in addition to the annual netcdf files that are created in the transient output directory (e.g. /output/cime_run_dirs/quick_run_US-Ha1_ICB20TRCNPRDCTCBC/run) that we use for analysis (e.g. quick_run_US-Ha1_ICB20TRCNPRDCTCBC.h0.1999-01-01-00000.nc), there is a similarly named restart file that is output for the last year of the simulated transient period with an 'r' in place of 'h0' in the file name. This is what we'll use for restarting a previous ELM simulation to produce additional years of transient data.

Run the following code in the terminal window:

`docker run -t -i --hostname=docker --user=modeluser -v elmdata:/inputdata/ -v elmoutput:/output/ -v elmwork:/tmp/ yuanfornl/elm_docker2025:latest /bin/bash /scripts/restart_trans_run.sh --transient_years=16 --case_prefix=Rest_Trans --site_name=USHa1`


The above command is to run ELM at just one of our four FLUXNET sites (US-Ha1). If you're working with one of the other sites you'll need to change `--site_name` to match the site that you're working with, additional site names can be found [here](https://github.com/bamurphy5/Bridginggap_workshop_test/wiki/Tutorial-1:-Running-ELM-simulations-in-Docker). 

Once the additional years have been simulated, your terminal will display the message "CASE RUN HAS FINISHED"

![image](https://github.com/user-attachments/assets/b2c4d0f3-5fa3-466d-a132-3229d081af6b)


# Step 3: Examine your new transient output

Open a NEW terminal window (but don't close the old one) and run the following following command to start communication between Docker and Jupyter-Lab notebook.

`docker run -t -i  -v elmdata:/home/jovyan/inputdata -v elmoutput:/home/jovyan/output/ -v elmwork:/home/jovyan/work/ -p 8888:8888 yuanfornl/elm_simulation_tools:elmlab_3.3.2`

When this code has run successfully, the terminal window will provide two URLs, either of which can be copied and pasted into a browser window to open Jupyter-Lab notebook.

In Jupyter-Lab notebook, navigate to the scripts folder in the left-hand menu, and double click to open the notebook _"plot_ELM_variable_2D.ipynb"_ 

In the main Jupyter-Lab workspace, you should see document titled "An example of reading in and plotting one variable from ELM output" that has the NGEE Arctic logo. From here, you will follow the tutorial instructions in the Jupyter-Lab notebook to plot a selected variable from your new transient run (Rest_Trans case prefix). Note that there are a few dropdown menus in the Jupyter-Lab notebook that allow you to to select output from different simulation runs, look at data for all PFTs combined or individually, and choose specific years of transient data as well as specific output variables to explore. Variables in the drop down menu that end in "_vr" are vertically resolved, meaning they are output for each soil layer simulated by ELM.

# Step 4: Change a parameter value

At this point, you should have two terminal windows open: one that restarted the ELM transient year run and one that connected to Jupyter-Lab notebook to explore the data from that restarted transient simulation. You should also have a Jupyter-Lab environment open in a browser window.

In the JupyterLab environment, click the _home_ folder icon at the top of the left-hand menu so that the subfolders _inputdata_, _output scripts_, and _work_ are visible.

Open the _work_ folder, then open the _US-Ha1_ subfolder (or whatever your site name is) and double click on the _"clm_params.txt"_ file to open it. This file contains information on the flexible parameters (_variables_) in ELM that can be directly edited by users. The workspace should look like this:

![image](https://github.com/user-attachments/assets/df7fe003-b285-4f45-904d-b887840ee083)


Variables are defined for specific ‘dimensions’, the dimension options are ‘allpfts’, ‘pft’, ‘soilorder’, ‘levgrnd’, and ‘string_length’. ‘allpfts’ means a variable value is applied to all pfts that are being simulated, as in it can’t have unique values for different pfts. ‘pft’ means that a variable has unique values for each pft (or it can at least, you could also set them all to the same value). ‘soilorder’ means a variable can have different values for different soil orders (soil order meaning gelisol, andisol, etc.). ‘levgrnd’ means a variable can have different values by soil layer (biogeochemistry is defined for the top 10 soil layers, but there are 15 total layers). ‘string_length’ is the number of characters a string can have. This is done because some variables only matter for certain dimensions, for example a variable like ‘pftpar28’, the minimum coldest monthly mean temp that a plant can survive at, needs to be specified for each pft but it doesn’t connect to soil layers so it doesn’t need to be specified for each soil layer as well.

In the clm_params.txt file, scroll down to lines 170-173, which have the header "slatop". This is where the parameter "slatop" is described.

![image](https://github.com/user-attachments/assets/f77fac7e-2dc8-40e9-ab88-adaf063bdbcc)


For each variable, the following information is provided:
* Data type (“double” in example screenshot below, other options might include “char” for character string, “int” for integer, etc.)
* Variable abbreviated name (“slatop”)
* The dimension the variable is specified for ([pft])
* The units of the variable (m^2/gC)
* The long name for the variable 
* Some variables also specify the coordinates that the parameter is applied to (‘pftname’), this relates it to a pft name (like broadleaf_deciduous_boreal_shrub) instead of just a pft number associated with that pft (#12 for example)

Scroll to lines 1104-1129. This is where you can what the _pftname_ coordinate options are. There are 25 pft names given because in this branch of ELM there are 25 pft options that can be used. 

![image](https://github.com/user-attachments/assets/3384301c-e11a-49dc-8cd8-417abbe0d3d9)


Now scroll to lines 1327-1329. You will see a list of 25 values for _slatop_, one for each pft name.

![image](https://github.com/user-attachments/assets/662fd038-cd6c-462e-b77b-2fc2364ab29c)

We are going to modify the the 8th value in this list from a value of 0.03 m2 gC leaf-1 to 0.0165 m2 gC leaf-1. Do this by double clicking the value to edit the text directly. This edit means this parameter is changed for all broadleaf_deciduous_temperate_tree in future simulations (because location 8 corresponds to broadleaf_deciduous_temperate_tree). Note that this is a made up value for illustrating the process of changing a parameter. In reality, changing a parameter would be based on established values in literature or field/lab observations.

![image](https://github.com/user-attachments/assets/261ca10a-4eef-47e0-9496-b645b10e65d4)


Jupyter-Lab will automatically save this modified version of clm_params.text. To be safe though, you can also go to File and select "save text."

The modified _clm_params.txt_ will be used to overwrite _clm_params.nc_ when you next run OLMT (OLMT requires .nc files, it was just exported to a .txt file for easy viewing/editing).

# Step 5: Re-run a transient simulation with the adjusted parameter value

Now that the parameter value for _slatop_ has been modified, we want to rerun the transient simulation with this new parameter in the mix. To do this, locate the terminal window where you ran the last transient restart in step 2. The last message in the terminal should read **"DONE docker ELM runs!"**.
Copy and paste the following command to restart the simulation using the _restart_trans_run.sh_ command. 

Note that this time we are specifying a new prefix to be assigned to the output (_"Trans_SLA"_) so this run can be differentiated from the earlier transient restart run that used the default prefix (_"Trans"_).

`docker run -t -i --hostname=docker --user=modeluser -v elmdata:/inputdata/ -v elmoutput:/output/ -v elmwork:/tmp/ yuanfornl/elm_docker2025:latest /bin/bash /tools/OLMT/examples/restart_trans_run.sh --transient_years=1 --case_prefix=Trans_SLA`

# Step 6: Visualizing the newly simulated ELM output

* In the browser window that has the Jupyter-Lab environment open, go to the notebook _"Plot_ELM_variable_2D.ipynb"_ again.
* Click the circular arrow button near the run button to restart the kernel. This will allow the notebook to restart communication with docker and access the new simulation data you just produced.
* This time, you will want to select the output data from the simulation we just ran with a new _slatop_ parameter value. Remember that this will have the prefix "Trans_SLA" since we specified that in the transient restart command.
* Click around and explore some of the output variables to see how they were impacted by this change by alternating between the output from the original transient simulation and the new SLA transient run simulation. Make sure that whenever you change a dropdown menu option or a radio button, you do so when the blue progress bar was ABOVE the section of code you are choosing a new option for. If you hit run, the blue sidebar moves down, and the "old" section for the dropdown menu or the radio button shows up again then the code did not run with your new selection in place. Reselect and hit run again. If your run button disappears in the Jupyter-Lab notebook (annoying bug that we have noticed occasionally creeps in) then you should go to the menu button and select _"run selected cells"_ or _"run selected cell and all cells below"_ depending on whether you want to progress forward by one step or move through to the end of the notebook.
* The default output variable to look at is _GPP_ but another interesting one to explore is _TLAI_ (total projected leaf area index).
__If we put these graphs side by side, we can see what differed between the two simulations. 

_GPP_ of PFT NAME HERE!!!!! (green line) was slightly higher with the SLA parameter value change:

INSERT SCREENSHOT HERE!!!!!!!!!!!!!!!!!!!!!!!!!!

TLAI of PFT NAME HERE!!!!! (green line again) was much lower following the SLA parameter value change:

INSERT SCREENSHOT HERE!!!!!!!!!!!!!!!!!!!!!!!!!!

# Step 6: Save the modified parameter file so you know what you changed!

* Back in Docker Desktop, navigate to the _Volumes_ tab in the left-hand menu. Open the _elmwork_ folder.
* In the list of containers listed under _"In Use"_ one should be have a green container symbol, indicating that it is active.
* Select the _"data"_ tab at the top of the container list. This should give you a folder named _US-Ha1_ that you can click to open. You should see a list of files that look like this:

INSERT SCREENSHOT HERE!!!!!!!!!!!!!!!!!!!!!!!!!!

* Click on the file named _clm_params.txt_ and three dots should show up on the far right (past the filesize). Click the three dots and select _"Save as..."_. Choose an appropriate location and filename to keep track of your work. You can see how tracking changes to the model and simulation output is an important part of keeping a clean and productive workflow going... the model output is only valuable as long as you know how it was produced!

## Nice work!

You've now learned how to restart a transient ELM run and change parameter values. Next, we'll compare our parameterized ELM output to tower data and evaluate model performance.

Click [HERE](https://github.com/bamurphy5/Bridginggap_workshop_test/wiki/Tutorial-4:-Comparing-parameterized-ELM-output-to-tower-data-and-evaluating-model-performance) to progress to Tutorial 4.








