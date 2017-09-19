# Variant calling

In Trinity, we provide a script to automatically run the [GATK pipeline for variant calling](https://software.broadinstitute.org/gatk/documentation/article.php?id=3891) using supertranscripts.

Be sure to download and install both Picard and GATK:

* download/install [Picard](https://github.com/broadinstitute/picard/releases/download/2.12.1/picard.jar) and set the installation directory to the environmental variable ${PICARD_HOME}
* [GATK](https://software.broadinstitute.org/gatk/download/) and set the installation directory to env var ${GATK_HOME}

In addition to having Trinity installed, you'll require [samtools](http://www.htslib.org/) and the [STAR](https://github.com/alexdobin/STAR/releases) aligner.  Both should be available via your PATH setting  (ex. typing 'which STAR' should return the path to the STAR aligner).


    % $TRINITY_HOME/util/run_variant_calling.py -h 

    ##################################################################
    #
    # Start
    # usage: run_variant_calling.py [-h] -st SUPERTRANSCRIPT_FILE
    #                                (-p PAIRED_READS PAIRED_READS | -s SINGLE_READS)
    #                                -o OUT_PATH [-l READLENGTH] [-t NTHREADS]
    #                                [-m MAXRAM]
    #
    # This script requires you have the following dependencies:
    # Samtools: "samtools" in your path
    # Java: "java" in your path
    # Picard-Tools: "$PICARD" with the path to Picard-Tools's bin
    # STAR: "STAR" in your path
    # GATK: "$GATK" with the path to GATK's bin
    #  
    # optional arguments:
    #   -h, --help            show this help message and exit
    #   -st SUPERTRANSCRIPT_FILE, --supertranscript SUPERTRANSCRIPT_FILE
    #                         Path to the SuperTranscripts fasta file.
    #   -p PAIRED_READS PAIRED_READS, --paired PAIRED_READS PAIRED_READS
    #                         Pair of paired ends read files.
    #   -s SINGLE_READS, --single SINGLE_READS
    #                         Single reads file.
    #   -o OUT_PATH, --output OUT_PATH
    #                         Path to the folder where to generate the output.
    #   -l READLENGTH, --readlength READLENGTH
    #                         Size of the reads (used for STAR --sjdbOverhang). If
    #                         no value is specified the length of the first read
    #                         will be used.
    #   -t NTHREADS, --threads NTHREADS
    #                         Number of threads to use for tools that are
    #                         multithreaded.
    #   -m MAXRAM, --maxram MAXRAM
    #                         Maximum amount of RAM allowed for STAR's genome
    #                         generation step (only change if you get an error from
    #                         STAR complaining about this value).
    #
    ###############################################################


# Haplotype Caller output

The Haplotype Caller output is a [standard vcf file](http://www.internationalgenome.org/wiki/Analysis/Variant%20Call%20Format/vcf-variant-call-format-version-40/). By default this script produces the regular vcf file and a filtered vcf as suggested by the GATK guideline: filter clusters of at least 3 SNPs that are within a window of 35 bases between them, using Fisher Strand values (FS > 30.0) and Qual By Depth values (QD < 2.0).
The filtered vcf will still contain all original calls, but the FILTER column will have either PASS for calls that passed all filters, or the name of the filter that they did not pass.

For additional filtering, please refer to the (GATK VariantFiltration documentation](https://software.broadinstitute.org/gatk/documentation/tooldocs/current/org_broadinstitute_gatk_tools_walkers_filters_VariantFiltration.php).


