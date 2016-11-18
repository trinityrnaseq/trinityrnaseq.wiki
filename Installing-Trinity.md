# Installing Trinity

After [downloading](https://github.com/trinityrnaseq/trinityrnaseq/releases) the software to a Linux server, simply type 
   
    make 

in the base installation directory.  This should build Inchworm and Chrysalis, both written in C++.  A version of gcc greater than 4.3 is required. Butterfly should not require any special compilation, as its written in Java and already provided as portable precompiled software, but *Java-1.7* (or higher) is required.

Afterwards, you may want to build the additional plugin components that provide support for downstream analyses in which case you would then type:

    make plugins


Additional tools required for running Trinity include:

- [bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml)

Trinity has been tested and is supported on Linux.


To test your installation of Trinity, try assembling the small sample data set provided with Trinity like so:

    cd sample_data/test_Trinity_Assembly/
    
    ./runMe.sh

<a name="grid_conf"></a>
## [OPTIONAL] Adapting Trinity to a computing grid for parallel processing of naively parallel steps

Trinity has many parallel-components, all of which can benefit from having multiple CPUs on a single server, but there are also cases such as in Chrysalis and Butterfly where tens of thousands to hundreds of thousands of commands can be executed in parallel, each having independent inputs and outputs.  These naively-parallel commands can be most efficiently computed in the context of a compute farm, submitting each of the commands (or batches of them) to individual nodes on the computing grid.  

To launch the parallel jobs onto your computing grid, you (simply?) need to have a way of launching a set of commands onto your computing platform.  This should be a script that you have (or write) that can take a single parameter:  a file that contains the list of commands to execute.   It should also ensure that all commands complete successfully.  Specify the path to your script via the '--grid_exec' parameter.  This is described in the Trinity usage (under Trinity --show_full_usage_info) as so:


    #  --grid_exec <string>                 :your command-line utility for submitting jobs to the grid.
    #                                        This should be a command line tool that accepts a single parameter:
    #                                        ${your_submission_tool} /path/to/file/containing/commands.txt
    #                                        and this submission tool should exit(0) upon successful 
    #                                        completion of all commands.
    #
    #  --grid_node_CPU <int>                number of threads for each parallel process to leverage. (default: 1)
    #
    #  --grid_node_max_memory <string>         max memory targeted for each grid node. (default: 1G)
    #
    #            The --grid_node_CPU and --grid_node_max_memory are applied as 
    #              the --CPU and --max_memory parameters for the Trinity jobs run in 
    #              Trinity Phase 2 (assembly of read clusters)
    #
    #


If you're interested in using a flexible grid submission system to facilitate such submissions to a computing platform, you might have a look at <http://hpcgridrunner.github.io/>.  
