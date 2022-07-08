Some common issues we've encountered during compilation or run time and how they were resolved

## Compilation

### preRules.am file

You may need to add:

    > WARN += -Wno-error=pointerbool-conversion

This prevents warnings associated with converting pointers to boolean from halting compilation

    > WARN += -Wno-error=misleading-indentation

This prevents warnings associated with improper indentation (Due to stricter rules as newer versions of gcc are used) from halting compilation

## Run time

* Updates in the code often contain additional parameters in the prm files. Errors at run time will often inform you which parameter(s) can't be located in which prm file. Often adding the parameter with a default value = 0 will be sufficient.


* `/bin/sh: 1: ./RunAtlantis.sh: not found` - often due to having a windows end of line (EOL) format (CR LF). Convert to Linux EOF (LF) using notepad++. See [here](https://github.com/NOAA-EDAB/neus-atlantis/wiki/How-to-run-NEUS-Atlantis#runatlantissh)

* `/bin/sh: 1: ./RunAtlantis.sh: Permission denied` - often due to the file not being executable. This can happen if copied from a windows machine to a Linux server. `chmod 774 RunAtlantis.sh` should make it executable to you and your group



## Stable versions

Only some versions of the code base can be compiled or run. We have had success with the following versions. While getting the model to compile is a good first step. Getting it to run for different versions of the code base using the same parameter files can be challenging since the models requirements for inputs changes over time.

* 6536
* 6626



