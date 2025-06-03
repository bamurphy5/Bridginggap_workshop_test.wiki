*These instructions are adapted from the Next Generation Ecosystem Experiment in the Arctic (NGEE Arctic) ELM ModEx 2022 workshop (https://github.com/FASSt-simulation/fasst_simulation_tools/wiki)

Docker and the ELM containers required for _Bridging the Gap: Flux Data Meets Land Surface Models_ should be set up in advance of the workshop. There will be an optional help session on day 1 of the workshop (8/6/25) from 4:30-5:00 PST. If you encounter issues or have questions related to setting up Docker on your computer, please reach out for help via the workshop Slack channel **INFO HERE** :)

# 1. Download and Install the Docker Desktop Application

* Visit [https://docs.docker.com/get-started/get-docker/](https://docs.docker.com/get-started/get-docker/) and download the appropriate Docker Desktop Installer executable file (available for Mac, Windows, and Linux). The download should take <5 minutes.
* Open the Docker Desktop Installer that you downloaded. Note that this will require having admin privileges on your computer.
**_Windows users:_** When prompted, **uncheck the box** for "Use WSL 2 instead of hyper-V (recommended)"
* Close the installation box when it is done.

_**Additional step for Windows users:**_ You will need to add your computer to the docker-users group. Do this by going to the search bar on your bottom taskbar and search/select "Windows PowerShell", open the app by right-clicking and choosing "Run as administrator." 

![image](https://github.com/user-attachments/assets/9e7748f2-3774-4f17-bcf2-dd2e37aff02a)


In the terminal window that opens up, you will type the below code but you need to replace "ornl\9v6" with the appropriate details for your username and computer. The code below currently is for Bailey's username (9v6) on her ORNL computer. 

`Add-LocalGroupMember -Group "docker-users" -Member "ornl\9v6"`

To check what the structure for your specific PC is, click on the windows button in the bottom left hand corner. Select the gear symbol for settings. In the window that opens, select "Accounts" then click the "Your info" tab on the left-hand menu. You should see the information as part of your user profile. Don't forget to hit enter after you have put in the modified code before closing your terminal window!

![image](https://github.com/user-attachments/assets/54ac8dbc-42ec-47da-bbba-b29c01cf08ad)


