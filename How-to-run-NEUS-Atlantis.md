Before you attempt run NEUS-Atlantis please ensure that the example model is running on your desired platform. Please make sure you have followed the instructions in [Getting Started](https://github.com/NOAA-EDAB/neus-atlantis/wiki/Getting-started) before you read further. The example program will run in seconds, NEUS-Atlantis may take 10-12 hours.

## Setup

* Clone this repository (`neus-atlantis`)
* Copy the source code (`atlantis` folder) from the CSIRO SVN into the root of the cloned repo
* Copy the `.svn` folder into the root of the cloned repo

NOTE: Ensure that you get the appropriate revision of Atlantis (from the SVN repo). NEUS-Atlantis may or may not utilize the latest version, please check the latest [release](https://github.com/NOAA-EDAB/neus-atlantis/releases)


## Running in docker locally (windows)

* Start docker desktop (This will require elevated access)
* Open Windows PowerShell and navigate to the root directory of the cloned repo
* Build the docker image using the `Dockerfile` (already present in the root) using the following command:

    > docker build -t atlantis_docker .

This creates an image called `atlantis_docker`

* Run the container and export model output to folder

    > docker run -v Full_Path_to_currentVersion_folder:/app/model atlantis_docker
    
This will mount the model files to the `app/model` directory in the container. The model will run and the output will be exported to the folder name defined in the `Run_Atlantis.sh` shell script found in `currentVersion` folder

* Contents of `RunAtlantis.sh` script

    > find /app/model -type f | xargs dos2unix
    >
    > atlantisMerged -i neus_init.nc 0 -o neus_output.nc -r at_run.prm -f at_force_LINUX.prm -p at_physics.prm -b at_biology.prm -h at_harvest.prm -e at_economics.prm -s neus_groups.csv -q neus_fisheries.csv -t . -d outputFolder

The first line deals with line ending issues. It converts all windows line endings (files found in the `app/model` folder) to linux format. The second line runs the Atlantis model. The output folder is specified after the `-d` flag. In this case it is called `outputFolder`. The other file names (.prm,csv,nc) are input files all found in the `currentVersion` folder

* There are a suite of scripts in the [R](https://github.com/NOAA-EDAB/neus-atlantis/tree/master/R) folder of this repo to process the output.

## Running in docker on server (mars)

* Start PuTTY and log in to mars
* Navigate to `EDAB/ATLANTIS` directory. (Ultimate goal)
* Build the docker image using the `Dockerfile` (already present in the root) using the following command:

    > docker build -t atlantis_docker .
    
This creates an image called `atlantis_docker`

Note: once this image has been built it only needs to be built again if the source code changes. This also assumes the SVN repo has been copied to the `EDAB/atlantis` folder

***If you receive an error message like "cannot connect to the Docker daemon", please send a ticket to ITD helpdesk asking if you can be added to the docker group for running apps on mars***

* Run the container and export model output to folder

    > docker run -v /full_path_to_currentVersion_folder:/app/model atlantis_docker
    
This will mount the model files (in the `currentVersion` directory) to the `app/model` directory in the container called `atlantis_docker`. The model will run and the output will be exported to the directory name defined in the `Run_Atlantis.sh` shell script. The output directory will be created insde the `currentVersion` directory.

* To create an output directory in a location other than within `currentVersion`

    >  docker run -v /full_path_to_currentVersion_folder:/app/model \
 -v /full_path_to_newDir:/app/model/outputFolder \
 atlantis_docker
 
This will save the output from the model run to the `newDir` folder. Note: The `outputFolder` name needs to match the folder name specified in the `Run_Atlantis.sh` script.

As an alternative to using `-v` you can use `--mount` (Docker now recommends this!).

   > docker run --mount "type=bind,src=/full_path_on_server/currentVersion,dst=/app/model" \
    --mount "type=bind,src=/full_path_on_server_to_output_directory,dst=/app/model/output"  \
    atlantis_docker



## Running on windows locally


> ./atlantismain -i neus_init.nc 0 -o neus_output.nc -r at_run.prm -f at_force_WIN.prm -p at_physics.prm -b at_biology.prm -h at_harvest.prm -e at_economics.prm -s neus_groups.csv -q neus_fisheries.csv -t path-to-repo\currentVersion -d outputFolder 1>1a.junk 2>2a.junk
>

* Alternatively you can run the batch file `run_command.sh` found in the `currentVersion` directory

Note: replace `outputFolder` with the full path to where output from the model should be saved


### 2019 run structure

Includes fishing, last updated 20190917

#### Under windows:
   atlantismain\_6456 -i RMinit4\_2019.nc 0 -o
    atneus\_v15\_test2008hydro\_20180208.nc -r
    at\_run\_neus\_v15\_RM\_scale\_0503.prm -f
    at\_force\_neus\_v15\_DE\_WIN\_RM\_newHydro\_highnuts.prm -p
    at\_physics\_nuts\_neus\_v15\_DE\_eddys.prm -b
    at\_biol\_neus\_v15\_scaled\_diet\_20181126\_2.prm -h
    at\_harvest\_neus\_v15\_FC\_RG\_5\_16\_19.prm -e
    at\_economics\_neus\_DE\_New.prm -s NeusGroups\_v15\_unix\_RM.csv -q
    NeusFisheries\_v15\_5\_17\_19.csv -t C:.morse\_RM -d 20190916dta
    1\>1a.junk 2\>2a.junk

 

#### Under Linux
 atlantisMerged -i RMinit4\_2019.nc 0 -o
    atneus\_v15\_test2008hydro\_20180208.nc -r
    at\_run\_neus\_v15\_RM\_scale\_0503.prm -f
    at\_force\_neus\_v15\_DE\_LINUX\_RM\_newHydro\_highnuts.prm -p
    at\_physics\_nuts\_neus\_v15\_DE\_eddys.prm -b
    at\_biol\_neus\_v15\_scaled\_diet\_20181126\_2.prm -h
    at\_harvest\_neus\_v15\_FC\_RG\_5\_16\_19.prm -e
    at\_economics\_neus\_DE\_New.prm -s NeusGroups\_v15\_unix\_RM.csv -q
    NeusFisheries\_v15\_5\_17\_19.csv -t /home/ryan/Git/atneus\_RM -d
    20190626a 1\>1a.junk 2\>2a.junk

t: location of local git folder

