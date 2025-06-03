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

It should look like this:

![image](https://github.com/user-attachments/assets/54ac8dbc-42ec-47da-bbba-b29c01cf08ad)

To check what the structure for your specific PC is, click on the windows button in the bottom left hand corner. Select the gear symbol for settings. In the window that opens, select "Accounts" then click the "Your info" tab on the left-hand menu. You should see the information as part of your user profile. Don't forget to hit enter after you have put in the modified code before closing your terminal window!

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

