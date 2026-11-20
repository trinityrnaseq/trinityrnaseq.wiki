## How do I combine paired-end and single-end reads?

Our recommendation for doing this has changed over time and across different Trinity software versions.  Trinity doesn't have great support for using mixed single-end and paired-end data, and the setup process for shoe-horning the data into Trinity involves a few manual steps.

1. If you want to quality trim your data, run [Trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic) (or other) directly.

2. Run [in silico normalization](Trinity-Insilico-Normalization) separately for each of your libraries.

3. Combine all your reads into one fastq file. Paired reads must keep their /1 and /2 name suffixes. Keeping mates adjacent (interleaved, /1 then /2) is safest.

4. Run Trinity like so:

    %  Trinity --single combined_reads.fastq --no_normalize_reads  --run_as_paired  ...

>**Strand-specific data:** this works only if you first reorient *every* read, both mates of each pair plus any single-end reads, so they all match the transcribed (sense) strand. Then add `--SS_lib_type F`. For dUTP libraries (`RF`), reverse-complement the /1 reads (and any antisense single-end reads) and leave the /2 reads as they are. Reads left in their original sequencer orientation will assemble poorly, and Trinity can't detect this for you. Trinity prints a warning whenever `--run_as_paired` is combined with `--SS_lib_type`. Requires Trinity v2.16.0 or later; earlier versions reject this combination.
>
>If you have only paired-end data, don't use this workaround: give the original files with `--left`/`--right` and `--SS_lib_type RF` (or `FR`), and Trinity reorients them itself.


## How do I combine strand-specific and non-strand-specific reads?

There is no good way to combine strand-specific data with non-strand-specific data, unless you decide to treat the entire data set as non-strand-specific.
