# Sample-Specific Expression Analysis in Many Sample Comparisons

If you have many samples that you've compared in pairwise comparisons, you may be interested in those transcripts that are consistently up- or down-regulated in certain samples or sets of samples.   This is the case when exploring a tissue-specificity analysis where you may have RNA-Seq data sets from a number of different samples.  In Trinity, we have a framework we developed for doing this, which we leveraged for our analysis of the [Axolotl transcriptome](http://www.cell.com/cell-reports/abstract/S2211-1247(16)31770-3).

Before following the protocol below, you should have performed a [differential expression analysis](Trinity-Differential-Expression) at the gene or transcript level.  For the steps below, we'll use a transcript differential expression analysis as our example.  If you decide to explore this at the gene level, operations are identical, but use the gene-relevant files instead of the isoform-relevant files (DE results and expression matrix).

## Average expression across sample replicates

We'll want an expression matrix where each sample type (eg. tissue; column in the matrix) is represented by a single expression value per transcript.

Run the following to create a new expression matrix with replicate values averaged.

>Be sure to run all operations from within your differential expression analysis directory (contains *.DE_results files).

    %  ${TRINITY_HOME}/Analysis/DifferentialExpression/replicates_to_sample_averages_matrix.pl \
        --matrix ../Trinity_trans.TMM.EXPR.matrix \
        --samples_file ../samples.txt \
        --avg_log_val

The above should create a new file:  ../Trinity_trans.TMM.EXPR.matrix.avg_reps.matrix



