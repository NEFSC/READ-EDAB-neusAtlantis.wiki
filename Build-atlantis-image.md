

## Building an Atlantis Image

When on Parallel Works, it is relatively straightforward to create a new atlantis image based on the AtlantisTrunk code base and run an updated version of the model using NEUS-atlantis parameter files

There is NFS storage disk called `modelfiles` which is ALWAYS on and should be mounted to your cluster with mount point `/model`.
At the root you will find:

* User folders `user.name`. Within these folder you should clone the `READ-EDAB-neusAtlantis` repo
  * `sudo git clone https://github.com/Atlantis-Ecosystem-Model/AtlantisTrunk.git;`
  * use `checkout branch_name` to switch between branches
* A directory called `atlantisCode` in which source code and images are stored

## `AtlantisTrunk` directory

The code base repository should already be cloned and ready to use.
  * `sudo git clone -b main --single-branch https://github.com/Atlantis-Ecosystem-Model/AtlantisTrunk.git;`
  * use `sudo git pull` to pull/update from the source
  * use `sudo git describe --tags` to pull the tag for the latest release
  
There should also be a `Dockerfile` and a `Singularity` file ready for use.

To build a podman/docker image using version xxxx of the code base

`sudo podman build -t atlantis:xxxx .`

To build a singularity image

`sudo singularity build atlantisxxxx.sif Singularity`

To see all available images

`sudo podman images`

### Legacy Code

Prior to having the code on GitHub it was versioned with SVN. Snapshops of the code at different versions are stored in their own folders.
Example Docker and Singularity files are also present.
  
## Run code

Note: you'll need to create a local disk and mount it to your cluster. In the example below a disk was created and mounted with a mount point `atlantistemp`

`sudo podman run --rm --name scenario1 --mount "type=bind,src=/model/user.name/READ-EDAB-neusAtlantis/currentVersion/,dst=/app/model" --mount "type=bind,src=/atlantistemp/out1,dst=/app/model/output/" atlantis:xxxx`

When running newer versions of the code you will more than likely encounter runtim erors due to missing parameters. See the code base release notes to determine what needs to be added

  