Before you attempt run NEUS-Atlantis please ensure that the example model is running on your desired platform. Please make sure you have followed the instructions in [Getting Started](https://github.com/NOAA-EDAB/neus-atlantis/wiki/Getting-started) before you read further. The example program will run in seconds, NEUS-Atlantis may take 10-12 hours.

-   [Login to server](https://github.com/NOAA-EDAB/neus-atlantis/wiki/How-to-run-NEUS-Atlantis#login-to-server)
-   [Setup on server](https://github.com/NOAA-EDAB/neus-atlantis/wiki/How-to-run-NEUS-Atlantis#setup-on-server)
-   [Running docker on server](https://github.com/NOAA-EDAB/neus-atlantis/wiki/How-to-run-NEUS-Atlantis#running-docker-on-server-mars)
-   [Setup locally](https://github.com/NOAA-EDAB/neus-atlantis/wiki/How-to-run-NEUS-Atlantis#setup-locally)
-   [Running docker locally](https://github.com/NOAA-EDAB/neus-atlantis/wiki/How-to-run-NEUS-Atlantis#running-docker-locally-windows)
-   [Running on Windows](https://github.com/NOAA-EDAB/neus-atlantis/wiki/How-to-run-NEUS-Atlantis#running-on-windows-locally)
-   [RunAtlantis.sh](https://github.com/NOAA-EDAB/neus-atlantis/wiki/How-to-run-NEUS-Atlantis#RunAtlantissh)

## Login to server

-   Log on to the server using windows powershell (recommended on windows) or PuTTY
-   For windows powershell type `ssh username@mars.nefsc.noaa.gov` at the prompt and enter your password.
-   Navigate to `EDAB/atlantis` directory. (`net/work3/EDAB/atlantis`)

## Setup on server

Existing versions of the atlantis source code can be found in `net/work3/EDAB/atlantis/atlantisCode`. Each version will reside in its own folder titled `vxxxx` where `xxxx` is the version number. If a version you want to run doesn't exist then you will need to:

-   Make a new directory with the name `vxxxx`, eg. `v6536` for atlantis version 6536

-   Copy the `atlantis` and the `.svn` directories from the atlantis SVN repository into this new directory.

-   [Login](https://github.com/NOAA-EDAB/neus-atlantis/wiki/How-to-run-NEUS-Atlantis#login-to-server) to server

-   Navigate to the root directory (`EDAB/atlantis/`)

-   Edit the dockerfile. Replace `vxxxx` with the name of the new directory

-   Create the docker file for this version (don't forget the period!):

    > docker build -t atlantis_xxxx .

-   This creates an image called `atlantis_xxxx` where `xxxx` is the atlantis version number.

## Running docker on server (mars)

-   [Login](https://github.com/NOAA-EDAB/neus-atlantis/wiki/How-to-run-NEUS-Atlantis#login-to-server) to server (`mars.nefsc.noaa.gov`)
-   The docker image should already be made and ready for you to run. If you need to run a different version of the model you'll need to follow the [setup](https://github.com/NOAA-EDAB/neus-atlantis/wiki/How-to-run-NEUS-Atlantis#setup-on-server)

***If you receive an error message like "cannot connect to the Docker daemon", please send a ticket to ITD help desk asking if you can be added to the docker group for running apps on mars***

-   Run the container and export model output to folder, for example

    > docker run -it\
    > `--`mount "type=bind, src=\$PWD/currentVersion, dst=/app/model"\
    > `--`mount "type=bind, src=\$PWD/out, dst=/app/model/output"\
    > `--`user userID:groupID atlantis_6527

where userID and groupID can be obtained by typing `echo` \``id -u`\` and `echo` \``id -g`\` at the prompt.

This docker command will mount the model files (in the `currentVersion` directory, note `$PWD` is a global variable which stores the present working directory) to the `app/model` directory in the container (called `atlantis_6527`). The model will run and the output will be exported to the directory `full_path_to_output_folder`. Note: the output folder defined in the `Run_Atlantis.sh` shell script must match the name defined in the `dst` argument.

*CAUTION: Specifying your userID and groupID in the docker run command allows you, as the user, to delete any output files created by running atlantis.*

## Setup locally

-   Clone this repository (`neus-atlantis`)
-   Copy the source code (`atlantis` folder) from the CSIRO SVN into the root of the cloned repo
-   Copy the `.svn` folder into the root of the cloned repo
-   Do not copy the Dockerfile or makefile (they already exist in the repo)

NOTE: Ensure that you get the appropriate revision of Atlantis (from the SVN repo). NEUS-Atlantis may or may not utilize the latest version, please check the latest [release](https://github.com/NOAA-EDAB/neus-atlantis/releases)

## Running docker locally (windows)

-   Start docker desktop (This will require elevated access - ITD can help with this)

-   Open Windows PowerShell and navigate to the root directory of the cloned repo

-   Build the docker image using the `Dockerfile` (already present in the root) using the following command (don't forget the trailing period!):

    > docker build -t atlantis_docker .

This creates an image called `atlantis_docker`

-   Run the container and export model output to folder

    > docker run -it\
    > `--` mount "type=bind,src=/full_path_to_currentVersion, dst=/app/model"\
    > `--`mount "type=bind,src=/full_path_to_output_folder, dst=/app/model/output"\
    > atlantis_docker
    >
    > e.g.
    >
    > docker run -it\
    > `--`mount "type=bind,src=/c/users/.../currentVersion, dst=/app/model"\
    > `--`mount "type=bind,src=/c/users/.../out, dst=/app/model/output"\
    > atlantis_docker

This will mount the model files to the `app/model` directory in the container. The model will run and the output will be exported to the `out` folder. Note: the output folder defined in the `Run_Atlantis.sh` shell script must match the name defined in the `dst` argument.

## RunAtlantis.sh

-   Contents of `RunAtlantis.sh` script

    > find /app/model -type f \| xargs dos2unix
    >
    > atlantisMerged -i neus_init.nc 0 -o neus_output.nc -r at_run.prm -f at_force_LINUX.prm -p at_physics.prm -b at_biology.prm -h at_harvest.prm -e at_economics.prm -s neus_groups.csv -q neus_fisheries.csv -t . -d output

The first line deals with line ending issues. It converts all windows line endings (files found in the `app/model` folder) to linux format. The second line runs the Atlantis model. The output folder is specified after the `-d` flag. In this case it is called `output` (this must match the name specified in the `dst` argument). The other file names (.prm, .csv, .nc) are input files all found in the `currentVersion` folder

**PLEASE SAVE `RunAtlantis.sh` WITH UNIX LINE ENDINGS** . You can do this using notepad++ (Edit -\> EOL Conversions -\> Unix (LF))

-   There are a suite of scripts in the [R](https://github.com/NOAA-EDAB/neus-atlantis/tree/master/R) folder of this repo to process the output.

## Running on windows locally

As of version 6536 of Atlantis, it is not possible to compile the code on Windows. All efforts are now pursued via Docker.

Legacy code: \> ./atlantismain -i neus_init.nc 0 -o neus_output.nc -r at_run.prm -f at_force_WIN.prm -p at_physics.prm -b at_biology.prm -h at_harvest.prm -e at_economics.prm -s neus_groups.csv -q neus_fisheries.csv -t path-to-repo\currentVersion -d outputFolder 1\>1a.junk 2\>2a.junk \>

Note: replace `outputFolder` with the full path to where output from the model should be saved
