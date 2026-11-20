# Run Trinity Using Docker

<img src="https://raw.githubusercontent.com/wiki/trinityrnaseq/trinityrnaseq/images/docker_logo.svg" width=500 />

If you have [Docker](https://www.docker.com/) installed, you can pull [our image from DockerHub](https://hub.docker.com/r/trinityrnaseq/trinityrnaseq/), which contains Trinity and all software used for downstream analyses supported within the larger Trinity framework.

Pull the latest Docker image for Trinity like so:

    % docker pull trinityrnaseq/trinityrnaseq


Run Trinity like so (eg. as shown where with a very small test data set):

    % docker run --rm -v`pwd`:`pwd` trinityrnaseq/trinityrnaseq Trinity \
          --seqType fq \
          --left `pwd`/reads_1.fq.gz \
          --right `pwd`/reads_2.fq.gz
          --max_memory 1G --CPU 4 --output `pwd`/trinity_out_dir


## Downstream analyses using Dockerized Trinity:

Trinity is installed in the Docker container at '/usr/local/bin' (eg. /usr/local/bin/Trinity, /usr/local/bin/util/..., /usr/local/bin/Analysis/...).

Note, the container's default working directory is not your current directory, so include `-w $(pwd)` (or use full paths) when running commands on your mounted files.

Just use that path to access all tools installed within Trinity.

eg.

     %  docker run -v`pwd`:`pwd` -w `pwd` trinityrnaseq/trinityrnaseq \
          /usr/local/bin/util/align_and_estimate_abundance.pl


>With the above, just be sure to specify full paths to inputs and outputs.

<a name='trinity_singularity'></a>
# Running Trinity Using Singularity

<img src="https://raw.githubusercontent.com/wiki/trinityrnaseq/trinityrnaseq/images/singularity_logo.png" width=200 >

Singularity/Apptainer is easier and safer to use than Docker on shared systems, and is our preferred method for running Trinity. Build a Singularity/Apptainer image directly from the Docker Hub image for the release you want (Trinity v2.16.1 and later are distributed only via Docker Hub):

```
    %  apptainer build Trinity.simg docker://trinityrnaseq/trinityrnaseq:2.16.1
```

(`singularity build` works the same way.) Prebuilt .simg files for older releases (up to v2.15.2) remain available from the [Trinity Singularity Image Archive](https://data.broadinstitute.org/Trinity/TRINITY_SINGULARITY/). With the image built or downloaded, you can run Trinity like so:

```
    %  singularity exec -e Trinity.simg  Trinity \
          --seqType fq \
          --left `pwd`/reads_1.fq.gz  \
          --right `pwd`/reads_2.fq.gz \
          --max_memory 1G --CPU 4 \
          --output `pwd`/trinity_out_dir
```

All downstream analyses can be accessed similarly to the Docker instructions above, but using the Singularity execution syntax.

# Running other Trinity-supported analyses using the Docker or Singularity images.

The Trinity software is unpacked at /usr/local/bin in the images, and hence $TRINITY_HOME=/usr/local/bin

To run other Trinity-supported analyses, you can reference the corresponding utilities by replacing the call to Trinity in the above commands with the path to the script as found in the container according to /usr/local/bin as the base path.  For example:
   
```
   % singularity exec -e Trinity.simg /usr/local/bin/util/TrinityStats.pl
```

# MS-Windows Users Take Notice

Windows users trying to run things through Windows Subsystem for Linux (WSL), Singularity (and for all intents and purposes, Docker) won't work on WSL version 1 (WSL1) - it will only works on version 2 (WSL2).

This issue is related to the architectural differences between the two WSL versions, and has been mentioned elsewhere https://github.com/apptainer/singularity/issues/1791 and
https://superuser.com/questions/1465197/singularity-in-wsl .

