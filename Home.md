Welcome to the _Bridging the Gap: Flux Data Meets Land Surface Models_ modeling tutorials wiki!

This wiki provides a run-down of how we'll communicate during the workshop, a brief background on Docker and how it'll be used in this workshop, pre-workshop Docker steps that need to be completed, links to pages for each of the modeling focused tutorials, and a few additional resources. While this wiki is specific to the ELM-focused components of the workshop, the GitHub repository and associated binder for the eddy covariance flux focused tutorials can be found here: https://github.com/YujieLiu666/FCC_workshop_flux_test **update w/finalized link if it changes**!!!!!!!!!!!!!

Many of the ELM-specific materials for this workshop were originally developed for the Next Generation Ecosystem Experiment in the Arctic (NGEE Arctic) ELM ModEx 2022 workshop (https://github.com/FASSt-simulation/fasst_simulation_tools/wiki) by Benjamin Sulman, Shawn Serbin, Rich Fiorella, and Fengming Yuan, and have been adapted/expanded for this workshop by Bailey Murphy and Theresia Yazbeck. The Docker version of ELM used in this workshop utilizes the [Offline Land Model Testbed (OLMT)](https://github.com/dmricciuto/OLMT) framework developed by Dan Ricciuto. Special thanks to Fengming Yuan for getting ELM set up in Docker for us to use!


***


# How to communicate during the workshop

We'll be using Slack to facilitate communication throughout this workshop. Please also use the workshop Slack to ask questions if any challenges arise when completing the pre-workshop Docker instructions, you can tag Bailey Murphy or Theresia (Tera) Yazbeck with specific questions :)

Click HERE to join the _Bridging the Gap: Flux Data Meets Land Surface Models_ workshop Slack **UPDATE WITH LINK ONCE SET UP**!!!!!!!!!!!!!!


***


# What is Docker?

Docker is an open-source platform that "helps developers build, share, run, and verify applications anywhere without tedious environment configuration or management." Essentially it allows programmers to develop and test applications in self-contained computing environments (aptly named 'containers') that run on the host operating system. Applications (which includes things like land surface models!) are packaged in containers along with all the necessary code, packages, data, and libraries that are required to run and work with them, and those containers can easily be shared and used by other programmers/scientists that may have different computing environments. The container approach is especially useful for land surface modeling because land surface models often have complex dependencies and require specific versions of packages or modules for the model to compile successfully and run smoothly.

Additional information about Docker:
* Docker website: https://www.docker.com/
* Docker for beginners: https://docker-curriculum.com/
* Docker for dummies: https://dev.to/stevenmcgown/docker-for-dummies-2bff
* Helpful Docker commands: https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/Helpful-Docker-Commands

This workshop will use two Docker images, one for running ELM and one for analyzing ELM output and configuring parameter adjustment experiments. The motivation for using two separate containers is that this way we can have ELM simulations running in one container while simultaneously analyzing output from previous ELM simulations in the second container. Because we are using a Docker container to analyze model output, you do not need to install Python or any special libraries on your own computer. Everything needed to run the model or launch jupyter-lab for analysis is contained within the two containers that you download when following the instructions below for setting up your Docker environment.


***


# Pre-workshop task: Setting up Docker Desktop 

Step-by-step instructions for installing Docker Desktop and setting up your Docker computing environment are [available here](https://github.com/bamurphy5/Bridginggap_workshop_test/wiki/Instructions-for-setting-up-ELM-Docker). In order to cover as much ground as possible during the three day workshop, we ask that you complete these instructions prior to the start of the workshop. If you encounter issues, reach out to Theresia Yazbeck or Bailey Murphy (meeting organizers coordinating the ELM-focused tutorial components) via Slack. There will also be an optional help session on day 1 of the workshop (8/6/25) from 4:30-5:00 PST.


***

# Workshop Tutorials

The modeling component of this workshop includes four hands-on tutorials: 1) Running ELM simulations in Docker, 2) Visualizing ELM output and comparing to flux tower data, 3) Restarting a transient ELM run and changing parameter values, and 4) Comparing parameterized ELM output to tower data and evaluating changes.

## **Tutorial 1:** Running ELM simulations in Docker

This tutorial walks through the steps involved in running an ELM point simulation at one of the FLUXNET sites in Docker using the Offline Model Testbed (OLMT). This tutorial includes options for quick, intermediate, and regular duration runs. Click the link below to access Tutorial 1.

Tutorial 1: [Running ELM simulations in Docker](https://github.com/bamurphy5/Bridginggap_workshop_test/wiki/Tutorial-1:-Running-ELM-simulations-in-Docker) 

## **Tutorial 2:** Visualizing ELM output and comparing to flux tower data

This tutorial contains instructions for opening Jupyter-Lab in Docker, analyzing ELM output, and comparing to eddy covariance flux tower data using a series of provided scripts. Click the link below to access Tutorial 2.

Tutorial 2: [Visualizing ELM output and comparing to flux tower data](https://github.com/bamurphy5/Bridginggap_workshop_test/wiki/Tutorial-2:-Visualizing-ELM-output-and-comparing-to-flux-tower-data) 

## **Tutorial 3:** Restarting a transient ELM run and changing parameter values

This tutorial walks through how to restart an ELM run from previously generated history files to simulate a new transient period, and how to modify parameter values in ELM. Click the link below to access Tutorial 3.

Tutorial 3: [Restarting a transient ELM run and changing parameter values](https://github.com/bamurphy5/Bridginggap_workshop_test/wiki/Tutorial-3:-Restarting-a-transient-ELM-run-and-changing-parameter-values)

## **Tutorial 4:** Comparing parameterized ELM output to tower data and evaluating model performance

This tutorial expands on Tutorial 2 to compare ELM output from simulations with adjusted parameter values to default ELM output and flux tower data, as well as conducting basic model evaluation. Click the link below to access Tutorial 4. 

Tutorial 4: [Comparing parameterized ELM output to tower data and evaluating model performance](https://github.com/bamurphy5/Bridginggap_workshop_test/wiki/Tutorial-4:-Comparing-parameterized-ELM-output-to-tower-data-and-evaluating-model-performance) 


***

# Additional challenges

Given the diversity of workshop participant experiences, some of you might have time/interest in exploring additional challenges. Below are links to expanded tutorials on topics such as modifying ELM surface input files with site-specific data (soils, PFTs, etc.), running ELM simulations with perturbed meteorological forcing, and running ELM with tower-provided meteorological forcing. 

* Modifying ELM surface input files **INSERT LINK ONCE CREATED**!!!!!!!!!!!!!!!!!!!!!!!!
* ELM simulations with perturbed meteorological forcing **INSERT LINK ONCE CREATED**!!!!!!!!!!!!!!!!!!!!!!!!
* ELM simulations with tower-provided meteorological forcing **INSERT LINK ONCE CREATED**!!!!!!!!!!!!!!!!!!!!!!!!








