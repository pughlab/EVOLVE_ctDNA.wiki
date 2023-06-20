Welcome to the EVOLVE_ctDNA wiki! Here I outline some basic instructions for all analyses performed as part of the EVOLVE: ctDNA paper.

1) Once BAMs have been aligned, check for any contamination.

<pre><code>Extract basecounts at each SNP site:

perl run_agena_basecounts.pl -d /path/to/project/configs/evolve_ctDNA_raw_bams.yaml -t /path/to/project/configs/dna_pipeline_config.yaml -p /path/to/project/extdata/agena_snps_2col.txt -o /path/to/project/fingerprinting --no-wait -c slurm

cd /path/to/project/fingerprinting
Rscript agena_fingerprinting.R

where:
- evolve_ctDNA_raw_bams.yaml and dna_pipeline_config.yaml list file paths and tool versions
- agena_snps_2col.txt is a 2-column tab separated file with chromosome and position
</code></pre>

2) Run variant callers (not shown here) and generate ensemble mutation calls.

<pre><code>
Rscript custom_format_ensemble_mutations.R -p EVOLVE_ctDNA -o /path/to/project/Ensemble_calls --mutect mutect.tsv --mutect2 mutect2.tsv --varscan varscan.tsv --vardict vardict.tsv --strelka strelka.tsv --pindel pindel.tsv

where:
- each tool.tsv contains variant calls from all samples for each tool in MAF format

Do some minor formatting of mutation calls for cbioportal (merge with exome data [validated] and extract novel pathogenic hits [discovery]):
Rscript format_mutations_for_cbio.R
</code></pre>

3) Examine fragmentation profiles as a way to evaluate tumour content

<pre><code>Extract global fragment sizes (all reads) and those from reads covering high-confidence mutations:
perl run_get_insert_size.pl -t /path/to/project/configs/dna_pipeline_config.yaml -d /path/to/project/configs/evolve_ctDNA_combined_bams.yaml -o /path/to/project/fragment_size -c slurm --dry-run
</code></pre>

4) Assess tumour content using known tumour mutations (specifically, we use *TP53* mutations).

<pre><code>Extract basecounts at each somatic site:
perl run_bam_readcount.pl -d /path/to/project/configs/evolve_ctDNA_combined_bams.yaml -t /path/to/project/dna_pipeline_config.yaml -o /path/to/project/tumour_content -p /path/to/project/extdata/EVOLVE_panel_covered_mutations.bed --no-wait -c slurm

cd /path/to/project/tumour_content
Rscript format_and_plot_tumour_content_bamreadcount.R

where:
- evolve_ctDNA_combined_bams.yaml and dna_pipeline_config.yaml list file paths and tool versions
- EVOLVE_panel_covered_mutations.bed lists mutations sites in standard bed format
</code></pre>

Alternatively, tumour content can be estimated from the maximum VAF across all somatic mutations within cfDNA (from step #2).

<pre><code>Rscript compare_tumour_content_max_vaf.R</code></pre>

Finally, compare above tumour content estimates (*TP53*, max VAF) with proportion of short fragments (from step #3).
<pre><code>Rscript compare_tumour_content_estimates.R</code></pre>

5) Evaluate sensitivity metrics 

<pre><code>For each individual tool and the combined ENSEMBLE variant set:
Rscript validate_mutation_calls.R
</code></pre>

6) Find candidate reversion mutations.

<pre><code>i) get readcounts for germline positions (based on prior WES of normal DNA)
perl run_bam_readcount.pl -d /path/to/project/configs/evolve_ctDNA_combined_bams.yaml -t /path/to/project/configs/dna_pipeline_config.yaml -o /path/to/project/germline_snps -p /path/to/project/extdata/germline_snp_positions.tsv --no-wait -c slurm

ii) from the above list, find triallelic variants
Rscript find_triallelic_snps.R -p EVOLVE_ctDNA -d /path/to/project/germline_snps -t /path/to/project/extdata/germline_snp_positions.tsv

iii) find potential splice mutations
run_spliceAI.sh

iv) install and run findReversions (git@github.com:pughlab/findReversions.git)
Rscript find_reversions.R -d /path/to/project/Reversions -p EVOLVE_ctDNA -q /path/to/project/extdata/EVOLVE_exome_mutations.txt -m /path/to/project/HaplotypeCaller/cohort/VCF2MAF/2022-07-15_EVOLVE_ctDNA_mutations_for_cbioportal.tsv -v /path/to/project/Mavis/filtered_mavis_output.txt -t /path/to/project/extdata/CHARM-MMR_plus_EVOLVE_hg38.bed -x /path/to/project/extdata/known_exome_reversions.maf -s /path/to/project/SpliceAI/2022-07-14_EVOLVE_ctDNA_ensemble_mutations_SPLICEAI.txt -a /path/to/project/germline_snps2022-07-14_EVOLVE_ctDNA_triallelic_SNPs.tsv
</code></pre>