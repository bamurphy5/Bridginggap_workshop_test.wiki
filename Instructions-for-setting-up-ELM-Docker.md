*These instructions are adapted from the Next Generation Ecosystem Experiment in the Arctic (NGEE Arctic) ELM ModEx 2022 workshop (https://github.com/FASSt-simulation/fasst_simulation_tools/wiki)

Docker and the ELM containers required for _Bridging the Gap: Flux Data Meets Land Surface Models_ should be set up in advance of the workshop. If you encounter issues or have questions related to setting up Docker on your computer, please reach out for help via the workshop Slack channel **INFO HERE** :) There will also be an optional help session on day 1 of the workshop (8/6/25) from 4:30-5:00 PST.


***


# 1. Download and Install the Docker Desktop Application

* Visit [https://docs.docker.com/get-started/get-docker/](https://docs.docker.com/get-started/get-docker/) and download the appropriate Docker Desktop Installer executable file (available for Mac, Windows, and Linux). The download should take <5 minutes.
* Open the Docker Desktop Installer that you downloaded. Note that this will require having admin privileges on your computer.
**_Windows users:_** When prompted, **uncheck the box** for "Use WSL 2 instead of hyper-V (recommended)"
* Close the installation box when it is done.

_**Additional step for Windows users:**_ You will need to add your computer to the docker-users group. Do this by going to the search bar on your bottom taskbar and search/select "Windows PowerShell", open the app by right-clicking and choosing "Run as administrator."

![image](https://github.com/user-attachments/assets/9e7748f2-3774-4f17-bcf2-dd2e37aff02a)


In the terminal window that opens up, you will type the below code but you need to replace "ornl\9v6" with the appropriate details for your username and computer. The code below currently is for Bailey's username (9v6) on her ORNL computer. 

`Add-LocalGroupMember -Group "docker-users" -Member "ornl\9v6"`

It should look like this:

![image](https://github.com/user-attachments/assets/54ac8dbc-42ec-47da-bbba-b29c01cf08ad)

To check what the structure for your specific PC is, click on the windows button in the bottom left hand corner. Select the gear symbol for settings. In the window that opens, select "Accounts" then click the "Your info" tab on the left-hand menu. You should see the information as part of your user profile. 

Don't forget to hit enter after you have put in the modified code before closing your terminal window!


***


# 2. Open Docker Desktop and Modify Settings

* Open Docker Desktop
**_Windows users:_** you will need to do this by right-clicking on the docker app and selecting "Run as administrator". **It is extremely important to always open Docker Desktop with admin privileges!** Failure to do so can cause Docker Desktop to fail to start or repeatedly force quit soon after starting, as admin privileges are required for some of the Docker functionality.
* Skip the tutorial.
* Go to settings by clicking the gear symbol in the upper right-hand corner of the Docker app 
* Select the "Resources" tab on the left-hand menu --> select the "Filesharing" tab on the left-hand menu under "Advanced"
* Under "Virtual file shares" add the pathway to your computer's main drive and select the "+" symbol. This enables Docker to access and write to your computer. 
_**Windows users:**_ this will probably look like "C:\Users\username" where "username" is your local username on the computer
_**Mac users:**_ this will probably look like "/Users/username" where "username" is your local username on the computer
_**All users:**_ If you don't want to share your whole drive, you can also add only specific folders, e.g. "/Users/username/scratch"
* Hit the button "Apply and restart" in the bottom right hand corner of the window.
* When you're finished, your Resources file sharing table should look like the below Windows example image (with your username in place of '9v6')

![image](https://github.com/user-attachments/assets/92b6d363-5ba4-4098-a146-8d69ee29540b)

* Hit the 'X' in the upper right-hand corner to return to the main Docker screen.

_Note: If a directory containing your user directory is already in the list, there is no need to add the additional directory, and in fact Docker will ignore the new addition. For example, if /Users is in the list, then there is no need to add /Users/username because in that case Docker would have already been given access to directories within /Users._

**Troubleshooting:** If Docker Desktop fails to start or repeatedly force quits soon after starting, you may need to uninstall and reinstall the program. A very common mistake for Windows users is to forget to run with administrative privileges! Admin privileges are required for some of the backend functionality of Docker, this is an easy one to forget and even doing it once will muck things up for future runs. If this happens to you, the easiest thing to do is uninstall and reinstall Docker Desktop. For additional troubleshooting help visit https://docs.docker.com/desktop/troubleshoot-and-support/troubleshoot/topics/


***


# 3. Define Docker Volumes

Docker volumes are a tool to manage and store data generated and used by Docker containers. They exist outside of the container's direct file system so data that is stored in a volume is 'safeguarded' in a sense, meaning it won't be lost when a container is stopped, removed, or recreated, and volumes make it easier to backup data or share it between multiple isolated containers. You'll be setting up two Docker volumes, one to store input data for ELM and one to store data output by the model.

* In the Docker desktop app, select the "Volumes" tab on the left-hand menu
* Click the "Create (+)" button to create a new volume
* In the popup window, name your volume **elmdata** and hit "Create"
* Make a second volume called **elmoutput**

At this point, your Docker desktop volumes should look like this:

![image](https://github.com/user-attachments/assets/0c292103-bca6-4488-bc04-91fabb058feb)


***


# 4. Download the ELM Docker Container

We will be downloading two Docker containers for use in this workshop. One container houses ELM itself as well as associated modules and libraries required to run the model, and will be used solely for running model simulations. The other container has several scripts and associated packages that will be used to analyze ELM output. By using two containers, we can have model simulations running in one container while simultaneously processing and evaluating model output in the second container. First we will download the ELM Docker container. 

* Open a terminal window on your computer.

_**Windows users:**_ do this by going to the search bar on your bottom taskbar, searching and then selecting "Windows PowerShell" (again make sure you're running the program in admin mode)

_**Mac users:**_ click the magnifying glass on the right side of the menu bar on top of the screen (to open Spotlight search) and type "Terminal", then open the Terminal program

* In the terminal window, type or copy and paste the code below and hit enter

`docker pull yuanfornl/elm_docker2025:latest`

* The download will likely take 5-15 minutes to complete. The terminal window will display the files being downloaded along with progress arrows that grow from left to right as each download progresses, as shown in the image below. 

![image](https://github.com/user-attachments/assets/a94caf1f-35cd-4a88-bc04-d8a3af8fc5c5)

* When the download is done, you can check that the container actually made it into your Docker app. Select the "Images" tab in the left-hand menu in Docker. There should be an item that has the name "yuanfornl/elm_docker2025" and the tag "latest".

![image](https://github.com/user-attachments/assets/fa38e49d-0fd7-4275-be69-34aceb0a79c9)


***


# 5. Download Meteorological Data

The next step is to download the meteorological forcing data required by ELM to run. Typically, when running ELM on a remote server meteorological forcing data is stored in large gridded datasets and subset to the area of interest when submitting the model run. However, due to the enormous size of these gridded datasets (many are global datasets and span long time periods, for example 1850-2014!) they have been subset in advance for sites of interest, and the site-specific meteorological datasets are what we're bringing into our Docker container. 

* Open a terminal window on your computer the same way you did for previous steps (using the same window again is fine too if you still have it open).
* Type or copy and paste the following command into your terminal and hit enter.

`docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata yuanfornl/elm_docker2025:latest /scripts/download_elm_singlesite_forcing_data.sh`

* If the meteorological data download is working, you should see the download progressing with an arrow bouncing left to right like this:

![image](https://github.com/user-attachments/assets/58fc97d7-e1ce-4a2f-842c-efac80754cd6)

* When the download finishes, look in the 'Volumes' tab in your Docker app, click on 'elmdata' and you should see that the ELM data folder now contains several directories with required forcing data (it might take a minute to appear):

![image](https://github.com/user-attachments/assets/57b05d6d-050f-49ed-8e9f-1900c3a1ef35)


***


# 6. Download the ELM Analysis Docker Container

We are going to be using JupyterLab for exploring output from the ELM model runs. JupyterLab is a environment that allows python code, notebooks, and data to be bundled together. We have set up a specific container on Docker that includes code for graphing and analyzing ELM output to provide a few basic tools for data exploration without having to learn python from scratch. You can learn more about JupyterLab [here.](https://jupyterlab.readthedocs.io/en/stable/getting_started/overview.html)

* Open a terminal window on your computer (or use the existing terminal window if you still have it open).
* In the terminal, type or copy and paste the following code and hit enter:

`docker pull yuanfornl/elm_simulation_tools:elmlab_3.3.2`


***

If everything has proceeded successfully, at this point you should have two primary Docker images on your computer, one with ELM itself (yuanfornl/elm_docker2025) and one with the simulation analysis tools (yuanfornl/elm_simulation_tools). You can check this by clicking the 'Images' tab on the left-hand menu in Docker, it should look like this:

![image](https://github.com/user-attachments/assets/0336db60-5121-4a05-a488-c8375e52d914)

# HOORAY YOU DID IT! 
## You're all set for the _Bridging the Gap: Flux Data Meets Land Surface Models_ workshop :)

