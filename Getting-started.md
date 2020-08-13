There are several steps to be followed to get NEUS-Atlantis up and running on your machine. If you already have Atlantis running on your machine you can skip to [Running NEUS-Atlantis](#running-neus-atlantis) section

## Setup

### Permissions to access code

* Request access to [Atlantis wiki](https://confluence.csiro.au/display/Atlantis/) and to the [google-group](https://groups.google.com/forum/#!forum/atlantis-ecosystem-model) by sending an email to atlantis@csiro.au. You will be provided a user name and password to access the wiki.
* Log in to the wiki. Print, sign, scan, and email a copy of the license to CSIRO to receive access to the code base.
* You will be emailed a link to the code base section with instructions on how to get the latest model version or any previous revision you'd like. The code is in a subversion repository.
* Windows users have to option to install an application (TortoiseSVN) to checkout the code. This is recommended for people not familiar with subversion. Others (including mac, linux users) will use command line svn commands. There are instruction in the wiki on how to [checkout the code](https://confluence.csiro.au/display/Atlantis/Getting+the+source+code) using either option.
* Permissions to access the SVN repository should use the same credentials as provided to access the wiki
* All versions of the code contain an *example* folder containing files to test your Atlantis setup

## Installing and compiling the code

* At this point you have two options, build and run atlantis inside a docker container, or build and run atlantis locally.

### Using Docker containers

* You will first need to install [Docker Desktop](https://www.docker.com/products/docker-desktop) on your system and create an account on Docker Hub (From which you will be pulling base images)
* On windows, open Windows Powershell, and navigate to the folder containing the files downloaded from CSIRO SVN repo. Edit the `Dockerfile` to contain the following:

```
FROM debian:jessie
RUN apt-get update && apt-get install -yq build-essential autoconf libnetcdf-dev libxml2-dev libproj-dev subversion valgrind dos2unix nano

COPY .svn /app/.svn
COPY atlantis /app/atlantis

RUN cd /app/atlantis && aclocal && autoheader && autoconf && automake -a && ./configure && make && make install
WORKDIR /app/model

CMD ./RunAtlantis.sh
```

* Build the docker image, type

    > docker build -t atlantis_docker .

Don't forget to type the period! This will take 10-15 mins to build the image. 

### Local machine

You will first need to install  
* Visual Studio C++ 2010 Express Edition
* NetCDF4 (+DAP) which includes dependencies

both of which can be found on the [atlantis](https://confluence.csiro.au/display/Atlantis/Building+under+windows) wiki.

To build the source code

* Open the `atlantis_VS2010.sln` file in Visual Studio C++ 2010
* Right click on "solution atlantis_VS2020"
* Select "Build solution" or hit F7

The build process should show all projects succeeding and 0 failing. If you see errors please visit the [wiki](https://confluence.csiro.au/display/Atlantis/Building+under+windows). There are a list of common build errors with [fixes]()


## Running NEUS-Atlantis 

### Using Docker containers

* Clone this repository and create a folder in the root directory called `atlantisCode`
* Ensure that you get the appropriate revision of Atlantis (from the SVN repo) required to run NEUS-Atlantis (NEUS-Atlantis may or may not utilize the latest version, please check the latest [release](https://github.com/NOAA-EDAB/neus-atlantis/releases))
* Copy all of the source code from the SVN repo into `atlantisCode` folder (just the contents of the `atlantis` folder)
* Copy the `.svn` folder into the root directory
* Open Windows PowerShell and navigate to the root directory of the cloned repo
* Build the docker image using the `dockerfile` (already present in the root) using the following command:

    > docker build -t atlantis_docker .

This creates an image called `atlantis_docker`

* Run the container and export model output to folder

    > docker run -v Full_Path_to_model_code:/app/model atlantis_docker
    
This will mount the model files to the app/model directory in the container. The model will run and the outpu will be exported to the folder name defined in the Run_Atlantis.sh shell script

* Contents of RunAtlantis.sh script

    > find /app/model -type f | xargs dos2unix
    >
    > atlantisMerged -i neus_init.nc 0 -o neus_output.nc -r at_run.prm -f at_force_LINUX.prm -p at_physics.prm -b at_biology.prm -h at_harvest.prm -e at_economics.prm -s neus_groups.csv -q neus_fisheries.csv -t . -d outputFolder

The first line deals with line ending issues. It converts all windows line endings (in the files found in the `app/model` folder) to linux format. The second line runs the Atlantis model. The output folder is specified as the last argument to the command. It this case it is called `outputFolder` 


### Local machine

* Open up windows powershell
* Navigate to `currentVersion` directory inside the `neus-atlantis` repo.
* Enter the following:

> .\atlantismain -i neus_init.nc 0 -o neus_output.nc -r at_run.prm -f at_force_WIN.prm -p at_physics.prm -b at_biology.prm -h at_harvest.prm -e at_economics.prm -s neus_groups.csv -q neus_fisheries.csv -t path-to-repo\currentVersion -d outputFolder 1>1a.junk 2>2a.junk
>

* Alternatively you can run the batch file `run_command.sh` found in the `currentVersion` directory

Note: replace `outputFolder` with the full path to where output from the model should be saved
