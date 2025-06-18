This tutorial walks through the steps involved in running an ELM point simulation at one of the FLUXNET sites in Docker using the Offline Model Testbed (OLMT). Prior to starting this tutorial you will need to have Docker Desktop installed on your local machine and all necessary containers set up as outlined in the pre-workshop task [Setting up Docker Desktop](https://github.com/bamurphy5/Bridginggap_workshop_test/wiki/Instructions-for-setting-up-ELM-Docker).

This tutorial illustrates how to execute point ELM simulations at each of the four FLUXNET study sites (US-ARM, BR-Sa1, US-Ha1, and US-Syv) that we'll be evaluating during this workshop. A typical ELM simulation involves three stages 1) the accelerated decomposition (AD) spin-up period, 2) the standard spin-up period, and 3) the transient period. Spin-up periods are required so the model can build up soil layers and equilibrate carbon and nitrogen pools. Output from the transient period is what we're typically interested in evaluating. When submitting a simulation, we can adjust the amount of time to allocate for each of these three stages depending on our intentions for the model simulation. For example, if the goal is to quickly test whether the model can run successfully at a site or to get a sense for how changes to the model settings/inputs/parameters will impact model outputs at a high level (e.g. _"if I change X will all the vegetation die?"_) then a 'quick' simulation (e.g. 20 years AD spin-up, 30 years regular spin-up, 5-10 years transient) that takes 10-15 minutes to complete (_option #1_) is a good option. However, outputs from quick simulations should NOT be used for scientific inference because the model pools haven't had time to actually achieve a steady state and therefore don't produce scientifically trustworthy output. 

If you are wanting to do a model run to generate robust output for analysis, you will need to to perform a "regular" run (_option #2_) that includes an extensive spin-up period and includes more years of transient data. The longer spin-up period allows model pools to reach a steady state prior to the transient (historical) part of the simulation, which is the standard for robust model simulations. The long run also includes a transient simulation that covers the historical period from the starting point of 1850 through 2015. This is the most scientifically accurate version of the simulation to run and what we would want to do for publications and formal presentations. The default duration for AD spin-up, regular spin-up, and transient periods for a regular run is 200, 600, and 165 years, respectively. Sometimes we want a balance of speed and accuracy, so we are also including the settings for an "intermediate" run (_option #3_). This produces better quality data than the quick run but doesn't take quite as long as a regular run.

The simulations are controlled by a wrapper script that utilizes OLMT, developed and maintained by Dan Ricciuto ([ricciutodm@ornl.gov](mailto:ricciutodm@ornl.gov)). OLMT controls the creation, configuration, and execution of each simulation. At the completion of each simulation, the wrapper calls the "ncrcat" command to concatenate all transient simulation years and model variables into a new output file called "ELM_output.nc". This is a netcdf file (.nc file extension) that we will use Jupyter-Lab notebooks to analyze and explore.


***

# Option 1: Quick run (~10 min/site)

* To perform a quick run for a single site, you can copy and paste the following code in your terminal window and hit enter.

`docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata -v elmoutput:/output yuanfornl/elm_docker2025:latest /scripts/OLMT_docker_example.sh --site_name=beo --ad_spinup_years=20 --final_spinup_years=30 --transient_years=5 --case_prefix=quick_run`

Below is a breakdown of what each part of the code above is doing.

![image](https://github.com/user-attachments/assets/e8a2cfb1-4fe3-4443-8d37-ccb404091a71)

![image](https://github.com/user-attachments/assets/f5158405-6aa7-4048-9b54-657ddbb9a990)

![image](https://github.com/user-attachments/assets/aaf258c8-baa6-4bfb-935e-1c1be8a655b6)

![image](https://github.com/user-attachments/assets/134b394e-c67a-4e7a-a1ad-93f2720e977a)

The example code provided submits a simulation for the **Barrow Environmental Observatory (BEO) site (--site_name=beo)**, if you want to submit a run for one of the other FLUXNET sites you'll need to adjust the site_name tag.
* For simulations at the [ARM Southern Great Plains Site (US-ARM)](https://fluxnet.org/sites/siteinfo/US-ARM): --site_name=ENTER SITE CODE HERE!!!!!!!!!!!!
* For simulations at the [Santarem-Km67-Primary Forest Site (BR-Sa1)](https://fluxnet.org/sites/siteinfo/BR-Sa1): --site_name=ENTER SITE CODE HERE!!!!!!!!!!!!
* For simulations at the [Harvard Forest EMS Tower Site (US-Ha1)](https://fluxnet.org/sites/siteinfo/US-Ha1): --site_name=ENTER SITE CODE HERE!!!!!!!!!!!!
* For simulations at the [Sylvania Wilderness Area Site (US-Syv)](https://fluxnet.org/sites/siteinfo/US-Syv): --site_name=ENTER SITE CODE HERE!!!!!!!!!!!!

When ELM is performing a quick run, you will see code moving through your terminal window with a few stops and starts. When the run is complete the terminal window will look like this:

![image](https://github.com/user-attachments/assets/af761306-a5c4-4942-a556-fbe55b765b5f)

If you navigate to the ELM output directory specified in the above image (/output/cime_run_dirs) within Docker Desktop, you will see three new directories have been created to house your brand new ELM output. The directories follow a consistent naming convention; they use the prefix that was specified when submitting the run (--case_prefix=quick_run) followed by the site ID **(--site_name=beo was specified, but OLMT internally matches the site tag 'beo' to a longer site name 'AK-BEOG')**, and the last part of the directory name indicates which of the three simulation stages the output corresponds to. "*_ICB1850CNRDCTCBC_ad_spinup" is the output from the AD spin-up period, "*_ICB1850CNPRDCTCBC" is the output from the regular spin-up period, and "*_ICB20TRCNPRDCTCBC" is the output from the transient period. 

![image](https://github.com/user-attachments/assets/b0cd2410-8d49-48e3-a43c-7aebc2667390)

If you navigate into the transient output directory (/output/cime_run_dirs/quick_run_AK-BEOG_ICB20TRCNPRDCTCBC/run) and scroll down, you'll see a netcdf output file for each year of the transient simulation (in the red box below), this is what we will use for Tutorial 2. 

![image](https://github.com/user-attachments/assets/2112dc72-74aa-4f16-9d69-f6f92cb0de47)


# Option 2: Regular run (~2+ hours/site)

`docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata -v elmoutput:/output yuanfornl/elm_docker2025:latest /scripts/OLMT_docker_example.sh --site_name=beo --ad_spinup_years=200 --final_spinup_years=600`

Note that compared to the quick run scenario, in this run command ad_spinup_years was increased from 20 to 200 years, final_spinup_years was increased from 30 to 600 years, and transient_years was not specified, so it defaults to the full transient duration of 165 years (1850-2015).

When ELM is performing a long run, you will see code moving through your terminal window with a few stops and starts. Similar to the quick run above, when the run is complete the terminal window will say ****Concatenating netCDF output: DONE**** 

# Option 3: Intermediate run (~20 min/site)

`docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata -v elmoutput:/output yuanfornl/elm_docker2025:latest /scripts/OLMT_docker_example.sh --site_name=beo --ad_spinup_years=20 --final_spinup_years=30 --transient_years=50 --case_prefix=intermediate_run`

Scroll through the code above and see if you can piece out how different the ad_spinup, final_spinup, and transient period are for this version of the simulation compared to the quick and regular runs described above.

## Nice work!

You've now completed quick, intermediate, and regular duration ELM simulations. Looking in Docker Desktop, you should be able to see that a volume has been generated for each simulation. INCLUDE A SCREENSHOT OF THIS HERE!!!!!!!!! Next, we'll take a look at the model output from these simulations using Jupyter Lab notebooks. 

Click [HERE](https://github.com/bamurphy5/Bridginggap_workshop_test/wiki/Tutorial-2:-Visualizing-ELM-output-and-comparing-to-flux-tower-data) to progress to Tutorial 2. 



