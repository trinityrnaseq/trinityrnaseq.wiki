# Installing Trinity

>For a complete installation of Trinity, please see the versions and installation instructions in our [Dockerfile](https://github.com/trinityrnaseq/trinityrnaseq/blob/master/Docker/Dockerfile).   Better yet, use our [Docker](https://github.com/trinityrnaseq/trinityrnaseq/wiki/Trinity-in-Docker) or [Singularity](https://github.com/trinityrnaseq/trinityrnaseq/wiki/Trinity-in-Docker#trinity_singularity) images and there's no additional installation required! 


If you decide to install Trinity natively and not use the prepackaged images, then:

after [downloading](https://github.com/trinityrnaseq/trinityrnaseq/releases) the software to a Linux server, simply type 
   
    %  make 

in the base installation directory.  This should build Inchworm and Chrysalis, both written in C++. Butterfly should not require any special compilation, as its written in Java and already provided as portable precompiled software, but *Java-1.8* (or higher) is required.

>Note, starting with Trinity-v2.8, [cmake](https://cmake.org/) is required for building the software.

Afterwards, you may want to build the additional plugin components that provide support for downstream analyses in which case you would then type:

    %  make plugins

### Building on macOS

Trinity v2.16.3 and later build on macOS (Apple Silicon or Intel) with Apple's clang. Apple's clang does not include OpenMP, so first install Homebrew's `libomp` and CMake. Homebrew keeps `libomp` out of the default search paths, so tell the build where it is:

    %  brew install cmake libomp
    %  export CMAKE_PREFIX_PATH=$(brew --prefix libomp)
    %  export CXXFLAGS="-I$(brew --prefix libomp)/include"
    %  make
    %  make plugins

Without the two `export` lines, the Inchworm build stops with `Could NOT find OpenMP_CXX`. Homebrew's GCC also works: keep the two `export` lines and pass the compilers on the make command line, `make CC=gcc-14 CXX=g++-14 && make plugins CC=gcc-14 CXX=g++-14` (setting them in the environment instead, as in `CXX=g++-14 make`, builds the plugins with Apple clang). Alternatively, install Trinity with Bioconda (`conda install -c conda-forge -c bioconda trinity`), which needs no compiler setup.


Additional tools required for running Trinity include:

- [bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml)
- [jellyfish](http://www.genome.umd.edu/jellyfish.html)
- [salmon](http://salmon.readthedocs.io/en/latest/salmon.html)
- [samtools](http://www.htslib.org/)

>See versions of tools used in our [Dockerfile](https://github.com/trinityrnaseq/trinityrnaseq/blob/master/Docker/Dockerfile)

If you want to install Trinity in a central location (not required), you can

    %  make install

and it'll copy the software package to /usr/local/bin/trinityrnaseq-version

You can set the environmental variable TRINITY_HOME to point to this, which will make it easy to access both Trinity as well as supported downstream applications that come bundled with Trinity.  

    %   export TRINITY_HOME=/path/to/trinity/installation/dir

>You can put the above command in your ~/.bashrc file so it'll be available to you by default.

Additional installation requirements:

*  python 2.7 or 3.*  with numpy


Trinity has been tested and is supported on Linux.

To test your installation of Trinity, try assembling the small sample data set provided with Trinity like so:

    cd sample_data/test_Trinity_Assembly/
    
    ./runMe.sh


