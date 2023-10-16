CDF Distiller is a c++ utility (created by CSIRO) that creates a snapshot of the models end state and creates a new initial conditions (nc) file from this point in time. The model can then be run from this endpoint without having to run the model in its entirety.

To utilize CDF Distiller you will need to download the source code from CSIRO and add some additional lines of code to you Dockerfile. The resulting image will have dual functionality.

1. Run Atlantis
2. Run CDF Distiller

## Dockerfile

The Dockerfile for model version > 6669 will look like this:

    FROM ubuntu:18.04

    ENV TZ=America/New_York
    RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

    RUN apt-get update && apt-get install -yq build-essential autoconf libnetcdf-dev libxml2-dev     libproj-dev subversion valgrind dos2unix nano r-base

    COPY .svn /app/.svn
    COPY atlantis /app/atlantis
    COPY CDFDistiller /CDFDistiller

    # Compile atlantis code
    RUN cd /app/atlantis && aclocal && autoheader && autoconf && automake -a && ./configure --enable-rassesslink && make && make install

    # Compile CDF Distiller code
    RUN cd /CDFDistiller && aclocal && autoheader && autoconf && automake -a && ./configure && make && make install

    WORKDIR /app/model

    ENTRYPOINT ["sh"]

    CMD ["RunAtlantis.sh"]
    
    
The file structure should look like this

      --root
       |-- atlantis
       |   |__ altantis files
       |-- .svn
       |   |__ svn files
       |
       |__Dockerfile
    
     
