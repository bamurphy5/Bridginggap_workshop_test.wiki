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

SCREENSHOT OF WHAT IT SHOULD LOOK LIKE HERE!!!!!!!!!!!!!!!!!!!!!!!!!!!!

In the _script_ folder, find the notebook _"plot_ELM_variable.ipynb"_. You may need to expand the sidebar menu using your cursor so that you can read the full names of the notebooks listed. You can double click on the notebook script to open it in the viewer on the right. You will see a document open in the workspace that says "An example of reading in and plotting one variable from ELM output" and features the NGEE Arctic logo.

SCREENSHOT OF WHAT IT SHOULD LOOK LIKE HERE!!!!!!!!!!!!!!!!!!!!!!!!!!!!

At this screen shown below there are a few details worth pointing out to help you navigate this tool. These are highlighted using colored arrows in the screenshot below.

SCREENSHOT OF WHAT IT SHOULD LOOK LIKE HERE WITH ANNOTATIONS!!!!!!!!!!!!!!!!!!!!!!!!!!!!

* Run Button (green arrow): Hitting this run button will activate the portion of the document currently selected by the blue sidebar. If the portion of the document is a code box, the code will be run
* Blue sidebar (blue arrow): This sidebar shows your current place in the document and it will move downward each time you hit "run"
* Running code dot (pink arrow): this dot shows up when code is currently being run. If you hit the run button and it seems like nothing happened, check to see if this dot is still present. If so, give your computer a minute to think. The dot disappears when it is done.
* Code box (orange arrow): The text in this box is python code. Anything with "#" is commented out, ie that text does not "do" anything but provides notes and context for organizing the code. In the active code portions of the text, different text colors are used to differentiate different parts of the code (function types, different kinds of input, etc).


From here, you can follow the tutorial in the python notebook as it takes you through finding model output, choosing a variable to examine from the list of all available variables, and graphing the model output from the transient period.

You can save a csv file of a particular variable by using the to_dataframe.to_csv() method in python - assuming your variable is contained in an array called _vardata_, you can use `vardata.to_dataframe().to_csv("output_filename.csv")`

# Step 3: Shutting down Jupyter-Lab and freeing up your terminal

When you are finished, click on the File menu in the Jupyter-Lab environment and choose _"Shut down"_ This will stop the web-based environment and free up the terminal window where you started it in Step 1.


## Nice work!

You've now explored some of the ELM output that was generated in Tutorial 1. Next, we'll learn how to restart a transient ELM run and change parameter values.

Click [HERE](https://github.com/bamurphy5/Bridginggap_workshop_test/wiki/Tutorial-3:-Restarting-a-transient-ELM-run-and-changing-parameter-values) to progress to Tutorial 3.