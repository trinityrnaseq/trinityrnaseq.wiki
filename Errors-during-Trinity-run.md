## Understanding 'died with ret N' error messages

Trinity reports the raw return value of failed commands. Newer versions of Trinity translate these for you; for older versions, common values are:

| reported 'ret' value | meaning | typical cause |
|---|---|---|
| 9 or 35072 (exit code 137) | process was killed (SIGKILL) | ran out of memory, or killed by the job scheduler for exceeding requested RAM/time |
| 34304 (exit code 134) | process aborted (SIGABRT) | often running out of memory (eg. 'std::bad_alloc') or a crash |
| 32512 (exit code 127) | command not found | a required tool (eg. salmon, jellyfish, bowtie2, samtools) is not installed or not in your PATH |
| 256, 512, 65280 | the command exited with an error (exit code 1, 2, 255) | look at the error message printed just above for the actual cause |

Remember that --max_memory is a target for the steps that can be limited (jellyfish, sorting), not a hard cap on Trinity's total memory use, and each Butterfly process (one per --CPU) can use up to --bflyHeapSpaceMax. If processes are being killed, reduce --CPU and/or run on a machine (or request a job allocation) with more RAM.


<a name="recover_failed_partitions"></a>
## Trinity Phase 2 fails ('ParaFly died' / 'failed with ret ..., going to retry')

In Phase 2, Trinity assembles many small read partitions in parallel. If some of these fail, the failed commands are written to a 'FailedCommands' file in the output directory (newer versions report the file and example partition directories). To recover:

1. Find the actual cause by running one of the failed commands directly, or by looking at the error printed for it (usually running out of memory, a full disk / file-count quota, or a partition left half-written by an earlier crash).
2. Fix the cause (eg. lower --CPU, increase --bflyHeapSpaceMax, free disk space, or use --workdir on local disk).
3. Remove the failed partitions' '.out' directories (eg. 'trinity_out_dir/read_partitions/Fb_2/CBin_2345/c234567.trinity.reads.fa.out') and rerun your original Trinity command in the same output directory. Completed partitions are not re-run.


## Is it safe to resume a run in an existing output directory?

Rerunning the same Trinity command in the same output directory resumes after the last completed step. If you change the inputs or important parameters (reads, --SS_lib_type, --seqType, etc.), or a run was interrupted while a filesystem was failing, start in a new output directory instead, since earlier intermediate files would otherwise be reused.


## Salmon errors at the end of an otherwise-complete run

By default, Trinity uses salmon to quantify the final transcripts and removes those with negligible read support (see --no_salmon and --min_eff_read_cov). Trinity v2.16.2 and later require salmon 2.x (2.9.0 or later; tested with salmon 2.12.0), and stop with an explanation if another version is found. Trinity v2.16.1 required salmon 1.x instead. Older Trinity versions fail with errors such as "unexpected argument '--minAssignedFrags'" or "unrecognised option" when run with salmon 2.x. To fix this, install the salmon version your Trinity needs (for v2.16.2+: `conda install -c bioconda salmon=2.12`, or the binary from https://github.com/COMBINE-lab/salmon/releases/tag/v2.12.0; for v2.16.1: salmon 1.10), or use the Trinity Docker image, which includes a matching salmon. Alternatively, rerun the same command with --no_salmon added: the run will resume at the end and write the unfiltered assembly.


## Trinity process died due to 'std::bad_alloc'

This is an indicator that the process ran out of available RAM. If you have more RAM resources to make available to Trinity, then simply rerun your original Trinity command with the altered resources allocated and it should resume approximately where it left off.  

If you are resource limited, please consider running Trinity [here](Accessing-Trinity-on-Publicly-Available-Compute-Resources).  If you want to continue to try to run Trinity given your available resources, you can reduce the total RAM requirements by running Trinity with parameter '--min_kmer_cov 2'. Although the assembly should still be of high quality and require less RAM, lowly expressed transcripts may be more highly fragmented in the assembly.


## Butterfly fails with java "Exception in thread "main" java.lang.OutOfMemoryError: GC overhead limit"

Try running Trinity with the included parameters:  "--bflyHeapSpaceMax 12G --bflyGCThreads 1"

>Note, you may need to rerun your Trinity job in a new working directory so earlier outputs are not reused. Before starting from scratch, you might first try to delete the chrysalis/ subdirectory and then restart your original job with the parameters above - which will have it resume after the initial inchworm step.  If that fails, rerunning from the beginning in a new working directory would be the best solution.



<a name="ques_butterfly_GC_thread_fail"></a>
## Butterfly fails with java Error: Cannot create GC thread. Out of system resources.

There are a couple reasons why this error message might creep up.

1.  *all memory has been consumed on the machine*.  Each butterfly process wants to reserve 10G of maximum heap space.  If there's less than 10G of free memory on the machine per butterfly (--CPU setting), then java may not be able to initialize (depends on your OS configuration).  Try reducing the --CPU setting and rerunning your Trinity command. It should resume where it left off.

2.  Your server might be configured to allow only limited numbers of processes per user.  Check your hardware configuration like so:

```
    %  cat /etc/security/limits.conf 

     soft    memlock         unlimited
     hard    memlock         unlimited
     soft    stack           unlimited
     hard    stack           unlimited
        -    nofile          131072
     soft    nproc           unlimited
     hard    nproc           unlimited
```

There are various ways to deal with restricted settings (Google can help).


3.  *NUMA architecture*:  one of our users found that the java invocation required: -XX:ParallelGCThreads=<Numerical Thread Count>, otherwise it would try to use too many threads.

<a name="share_data_trin_devel"></a>
## Last resort - sharing your data privately with Trinity developers for debugging

A great way to share your data with the Trinity developers is through:
<https://mega.nz/>
as, a command-line interface can be used to easily download data from there.

Alternatively, [google drive](https://www.google.com/drive/) or [dropbox](http://www.dropbox.com) can be used.

Get the Trinity developers direct email address, rather than posting links to your data on the google forum for privacy concerns.  Trinity developers will not share your data, so no worries!

