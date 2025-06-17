For some purposes we might not necessarily need to run ELM simulations with the full AD spin-up, spin-up, and transient periods. We can also 'restart' an ELM simulation using saved spin-up output from a previous model run, and just simulate a new transient period. This is useful when testing changing parameter or surface file values to see how changes will impact current (transient) model output. 

# Step 1: Set up a new workspace volume

Make a new workspace volume named "elmwork" by running the following code in a terminal window

`docker volume create elmwork`

# Step 2: Restart an ELM simulation to produce HOW MANY!!!! years of new transient data

`docker run -t -i --hostname=docker --user=modeluser -v elmdata:/inputdata/ -v elmoutput:/output/ -v elmwork:/tmp/ yuanfornl/elm_docker2025:latest /bin/bash /tools/OLMT/examples/site_fullrun_docker_transient_nyears.sh --transient_years=1`

