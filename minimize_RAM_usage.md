# Minimize RAM usage by Trinity

If you have a large data set (hundreds of millions of reads), and need to reduce RAM usage, include the following parameters:

      --min_kmer_cov 2 --no_parallel_norm_stats --max_memory 50G

>if submitting a job to a computing grid, continue to set the max memory allocation to ~200G if possible, but leave the above parameters as is.

