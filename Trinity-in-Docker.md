# Run Trinity Using Docker

<img src="https://www.docker.com/sites/default/files/moby.svg" width=500 />

If you have Docker installed, you can pull our image from DockerHub, which contains Trinity and all software used for downstream analyses supported within the larger Trinity framework.

Pull the latest Docker image for Trinity like so:

    % docker pull trinityrnaseq/trinityrnaseq


Run Trinity like so (eg. as shown where with a very small test data set):

    % docker run --rm -v`pwd`:`pwd` trinityrnaseq/trinityrnaseq Trinity \
          --seqType fq --single `pwd`/reads.fq.gz \
          --max_memory 1G --CPU 4 --output `pwd`/trinity_out_dir


## Downstream analyses using Dockerized Trinity:

If you want to run downstream analysis steps as supported within the Trinity framework, first examine where Trinity is installed within the Docker container (which will differ depending on the latest release):

    % docker run trinityrnaseq/trinityrnaseq env |grep TRINITY

.

    TRINITY_VERSION=Trinity-v2.3.2
    TRINITY_CO=b54dc4d
    TRINITY_HOME=/usr/local/src/trinityrnaseq

Based on the environmental variables shown above, you can see that Trinity is installed at '/usr/local/src/trinityrnaseq'.

Just use that path to access all tools installed within Trinity.

eg.

     %  docker run -v`pwd`:`pwd` trinityrnaseq/trinityrnaseq \
          /usr/local/src/trinityrnaseq/util/align_and_estimate_abundance.pl





