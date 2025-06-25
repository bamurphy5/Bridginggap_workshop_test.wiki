THERE'S CURRENTLY NO ACTUAL FLUX DATA COMPARISON IN THIS TUTORIAL, NEED TO LINK THE R TUTORIAL THE FLUX TEAM IS WORKING ON AT THE BOTTOM AND ADD INSTRUCTIONS FOR IT TO LEAD INTO THAT!!!!!!!!!!!!!!!!!!


For this tutorial, we'll utilize Jupyter-Lab to visualize ELM output. EXPAND THIS INFO.


***


# Step 1: Initialize communication with the Jupyter-Lab environment

Jupyter-Lab exists within the Docker container you've already set up, to use it you need to initialize the Jupyter-Lab environment within Docker. To do this, run the following code in a terminal window:

`docker run -p 8888:8888 -v elmdata:/home/jovyan/inputdata -v elmoutput:/home/jovyan/output yuanfornl/elm_simulation_tools:elmlab_3.3.2`

![image](https://github.com/user-attachments/assets/db91a57f-ad46-4a65-b74f-3eeda47b583f)

![image](https://github.com/user-attachments/assets/1db13acc-e421-42bf-ace8-0f64fdabb88a)

![image](https://github.com/user-attachments/assets/88435682-a46b-40bc-bfd1-21662521f5d2)


Running this command will start a Jupyter-Lab Docker environment and the terminal window will look like this:

![image](https://github.com/user-attachments/assets/15c8b101-a39b-4939-bd3e-9dbd8f73b21c)


To access the Jupyter-Lab environment just copy and paste the URL that starts with "http:// 127.0.0.1:8888/lab? token=..." from the terminal window into your browser and hit enter. **Note that each time you start a Jupyter-Lab environment, a unique URL will be generated.**

![image](https://github.com/user-attachments/assets/59adba49-2d65-449a-a257-7509201e029c)


You should then see a Jupyter-Lab environment in your browser:

![image](https://github.com/user-attachments/assets/c41b4087-18d5-476a-b19d-43d5d4903a02)


# Step 2: Run provided scripts to look at ELM output

After your notebook environment starts in your browser, you can open and run different notebook scripts that have been included in the container. You can find example scripts on the "scripts" folder on the left of the screen, e.g.

![image](https://github.com/user-attachments/assets/7217ddb5-59df-49da-9f01-8111138c60fd)


In the _script_ folder, find the notebook _"plot_ELM_variable.ipynb"_. You may need to expand the sidebar menu using your cursor so that you can read the full names of the notebooks listed. You can double click on the notebook script to open it in the viewer on the right. You will see a document open in the workspace that says "An example of reading in and plotting one variable from ELM output" and features the NGEE Arctic logo.

![image](https://github.com/user-attachments/assets/26e115e3-cfa0-42b6-ab9b-fdb7ffae2564)

![image](https://github.com/user-attachments/assets/8203adeb-fe63-4c53-b47e-3f5284f4176f)


From here, you can follow the tutorial in the python notebook as it takes you through finding model output, choosing a variable to examine from the list of all available variables, and graphing the model output from the transient period. Note that the case names from the runs you've completed will automatically populate in the drop down menu, so you can pick whichever one you'd like to view the output from. 

![image](https://github.com/user-attachments/assets/da6b3416-64f6-40d2-8828-e8c39371a2b5)

From the dropdown menu you'll select which ELM output variable you want to investigate. Variables are listed using the abbreviations recognized by ELM (e.g. "GPP" is "gross primary production"), you can check out the long names and units for the different variables [here.](https://github.com/bamurphy5/Bridginggap_workshop_test/blob/main/ELM2022_AKSP_CNLwatershed.h0_metadata.txt). Some common ones of interest for comparing to flux tower measurements include GPP, NEE (net ecosystem exchange), ER (ecosystem respiration), and FCH4 (methane flux).

You can save a csv file of a particular variable by using the to_dataframe.to_csv() method in python - assuming your variable is contained in an array called _vardata_, you can use `vardata.to_dataframe().to_csv("output_filename.csv")`

Feel free to play around with additional scripts to visualize your ELM output :) For example, the script _plot_veg_data.ipynb_ allows you to plot multiple variables related to carbon and nitrogen pools and fluxes over time, with the option to average over user-specified time intervals:

![image](https://github.com/user-attachments/assets/bacefbca-12cf-4020-8e78-84d8c30c2e71)

You can also edit the provided scripts to meet your needs/interests!

# Step 3: Shutting down Jupyter-Lab and freeing up your terminal

When you are finished, click on the File menu in the Jupyter-Lab environment and choose _"Shut down"_ This will stop the web-based environment and free up the terminal window where you started it in Step 1.


## Nice work!

You've now explored some of the ELM output that was generated in Tutorial 1. Next, we'll learn how to restart a transient ELM run and change parameter values.

Click [HERE](https://github.com/bamurphy5/Bridginggap_workshop_test/wiki/Tutorial-3:-Restarting-a-transient-ELM-run-and-changing-parameter-values) to progress to Tutorial 3.