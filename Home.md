This is a quick guide on how to install and use PeakXus ChIP-exo/Nexus peak caller. The algorithm is described in:

Hartonen, T., Sahu, B., Dave, K., Kivioja, T., & Taipale, J. (2016). PeakXus: comprehensive transcription factor binding site discovery from ChIP-Nexus and ChIP-Exo experiments. Bioinformatics, 32(17), i629-i638.

# Table of Contents

[1. Installation](#1-installation)

[2. Options and parameters](#2-options-and-parameters)

[3. Example data sets and runs](#3-example-data-sets-and-runs)   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Example 1: Peak calling from a bam-file](#example-1-peak-calling-from-a-bam-file-assumes-fastqc-and-meme-are-installed)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Example 2: Peak calling from a fastq-file using UMIs](#example-2-peak-calling-from-a-fastq-file-using-umis-assumes-fastqc-meme-and-bwa-are-installed)   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Example 3: Allele specific binding analysis](#example-3-allele-specific-binding-analysis)

[4. Input file format specifications](#4-input-file-format-specifications)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Unaligned reads](#unaligned-reads)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Aligned reads](#aligned-reads)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UMI-labels](#umi-labels)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Chromosome names and sizes](#chromosome-names-and-sizes)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[HARS locations](#hars-locations)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[SNP calls](#snp-calls)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[genomic Allelic Ratios](#genomic-allelic-ratios-gars)  

[5. Output description](#5-output-description)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Peak calling](#peak-calling)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Allele specific binding analysis](#allele-specific-binding-analysis)  

[6. CPU time and memory consumption](#6-cpu-time-and-memory-consumption)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[PeakXus.py](#peakxus.py)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[testASB.py](#testasb.py)  
***

# 1. Installation

PeakXus is implemented with Python and tested only on Ubuntu Linux with Python version 2.7.6. At least 16 GBs of RAM is recommended for PeakXus to run smoothly. Before you are able to use PeakXus, the following Python-packages should be installed:

matplotlib - http://matplotlib.org/ (version tested with: 1.3.1)

Biopython - http://biopython.org/wiki/Main_Page (version: 1.63)

NumPy - http://www.numpy.org/ (version: 1.8.2)

SciPy - http://www.scipy.org/ (version: 0.16.0)

Pysam - http://pysam.readthedocs.org/en/latest/ (version: 0.8.4) (also requires Samtools (http://samtools.sourceforge.net/))


The PeakXus pipeline performs quality control using two external softwares, FastQC and MEME. Peak calling can be run without installing these tools, but in order to get full quality control results, one needs to install FastQC and MEME:

FastQC - http://www.bioinformatics.babraham.ac.uk/projects/fastqc/ (version: 0.11.2)

MEME - http://meme-suite.org/index.html (version: 4.10.2)

The analysis is divided into two subtasks: peak calling and allele specific binding (ASB) analysis. The easiest way to perform peak calling is to use the PeakXus-script found from this directory. It is a wrapper for several scripts and is capable of producing informative graphical results on top of the peak list even starting from a fastq-file. For peak calling only from a readily aligned, sorted and indexed bam-file, the Python libraries (+ Samtools) are enough for the program to run. But if you wish to perform the adapter trimming and alignment steps, also the following tools need to be installed:

cutadapt - http://cutadapt.readthedocs.org/en/stable/guide.html

bwa - http://bio-bwa.sourceforge.net/

To use the PeakXus.py script the src/ directory should be added to $PATH or the .py-files from the src/ directory should be copied to a directory already listed in your $PATH. If we assume you have unpacked PeakXus to directory home/PeakXus/, you should add the following line to your ~/.bashrc or whatever file you use to set your environment variables

`export PATH=$PATH:home/PeakXus/src`

Note that you need to give yourself execution rights for all python-python scripts in the PeakXus directory. You can access the documentation of the peak caller by reading README_PEAKXUS from this directory, or by typing

`PeakXus.py -h`

Documentation of the ASB analysis can be read from README_ASB and by typing

`testASB.py -h`

or

`SNPEffectToMotif.py -h`

[Back to top](#table-of-contents)
***

# 2. Options and parameters

* [PeakXus.py command line options](PeakXus.py-command-line-arguments)
* [testASB.py command line options](testASB.py-command-line-arguments)
* [SNPEffectToMotif.py command line options](SNPEffectToMotif.py-command-line-arguments)

[Back to top](#table-of-contents)
***

# 3. Example data sets and runs

More examples along with all the possible input parameters can be seen by typing

`PeakXus.py -h`

## Example 1: Peak calling from a bam-file (assumes FastQC and MEME are installed)

NOTE! I have been notified that the link to the example bam-file below does not work anymore. I will try to provide a working example soon. To test PeakXus on a readily aligned and indexed bam-file, you can download the CTCF ChIP-exo experiment published Rhee & Pugh by typing

`wget http://dldcc-web.brc.bcm.edu/lilab/MACE/bam/CTCF_replicate1.sorted.bam`  
`wget http://dldcc-web.brc.bcm.edu/lilab/MACE/bam/CTCF_replicate1.sorted.bai`

These files are provided by the authors of MACE ChIP-exo peak caller. Along with the bam-file and its index, PeakXus needs a file where chromosome names and sizes are listed each chromosome on its own line, name and size separated by a tab. For example for hg19 reference genome, this file can be downloaded from: 

https://genome.ucsc.edu/goldenpath/help/hg19.chrom.sizes

PeakXus analyses each chromosome separately. Assuming the bam-, bai-, and the hg19.chrom.sizes file are all in the directory where you are executing PeakXus from, peak calling can be performed by typing

`PeakXus.py CTCF_replicate1.sorted.bam ./ hg19.chrom.sizes`

List of all called peaks will be written to the same directory into a file all_transition_points.igv. This file should look exactly like the file example/all_transition_points.igv. A graphical summary of the results can be viewed from PeakXus_results.html and should look exactly like the file example/PeakXus_results.html.

[Back to top](#table-of-contents)

## Example 2: Peak calling from a fastq-file using UMIs (assumes FastQC, MEME and BWA are installed)

For this example we assume we have the input reads in reads.fastq and UMIs in labels.umi in the same directory where we are executing PeakXus from. Let us assume for simplicity that labels.umi looks like this (note that this is not a viable set of UMI-labels in reality!):

```
BC1    ACGT
BC2    CGTA
BC3    GTAC
BC4    TACG
```

The reference genome (notice that PeakXus assumes that the naming convention of chromosomes is "chr1" or "chrX" instead of the style "1" and "X") is in folder /path/hg19/ from where we need the path to the reference genome index (/path/hg19/hg19bwaidx) and the reference genome in fasta-format (/path/hg19/wg.fa). In case you do not have the index file for the reference genome, it can be created with bwa by typing:

`bwa index -p /path/hg19/hg19bwaidx -a bwtsw /path/hg19/wg.fa`

Now we can run PeakXus using four parallel processes by typing:

`PeakXus.py reads.fastq ./ /path/hg19/hg19.chrom.sizes --genome2 /path/hg19/hg19bwaidx --UMIs labels.umi --B2 4 --t2 4 --l3 4 --n3 4 --wg7 /path/hg19/wg.fa --p7 4`

Here the additional parameters relative to example 1 are:

&nbsp;&nbsp;&nbsp;&nbsp;--genome2 /path/hg19/hg19bwaidx -> path to the reference genome bwa-index

&nbsp;&nbsp;&nbsp;&nbsp;--UMIs labels.umi -> path to the file containing UMI-labels

&nbsp;&nbsp;&nbsp;&nbsp;--B2 4 -> length of the sequence saved to the BC-field of aligned bam-file

&nbsp;&nbsp;&nbsp;&nbsp;--t2 4 -> number of parallel processes used by bwa aln

&nbsp;&nbsp;&nbsp;&nbsp;--l3 4 -> length of used UMI-labels

&nbsp;&nbsp;&nbsp;&nbsp;--n3 4 -> number of parallel processes used by PeakXus

&nbsp;&nbsp;&nbsp;&nbsp;--wg7 /path/hg19/wg.fa -> path to the reference genome in fasta-format

&nbsp;&nbsp;&nbsp;&nbsp;--p7 4 -> number of parallel processes used by MEME

Note that values of --B2 and --l3 need not be identical. For example in the PeakXus-paper the ChIP-Nexus experiments have barcodes of type NNNNNCTGA, where the first five bases are random and the last four always fixed. In that case, the first nine bases should all be saved to the BC-field of the aligned bam-file (--B2 9), but only the first five used as the UMI in peak calling (--l3 5).

[Back to top](#table-of-contents)

## Example 3: Allele specific binding analysis

This example demonstrates the use of testASB.py and SNPEffectToMotif.py to analyse allelle specificity of transcription factor binding from ChIP-exo/Nexus data. We assume that the called peaks are in ./all_transition_points.igv, the reads in ./reads.bam, UMIs in ./UMI.bc and SNPs in ./chr*_SNPs.vcf. To retrieve the SNPs that overlap with called peaks, we type

`testASB.py all_transition_points.igv reads.bam UMI.bc chr*_SNPs.vcf -m 5 -n 24 > SNP_peak_overlap_m=5.tsv`

Here the parameters used are: -m 5 meaning that all SNPs that are at most 5 bps outside peak borders are included to the output, and -n 24 meaning that 24 parallel processes are used. It is strongly advised to analyse all the chromosomes in parallel as analysis takes several hours per chromosome, depending on the size of the input files.

Now we assume that the genomic Allelic Ratios (gARs) are in file ./gARs.tsv, the Position Weight Matrix (PWM) of the studied TF is in file matrix.pwm and the High-Affinity Recognition Sequence (HARS) locations in the reference genome are in file HARS.gff. Using these files as input, we can investigate the effect of the SNPs to the TF-specific High-Affinity Binding Sequence (HARS) with SNPEffectToMotif.py:

`SNPEffectToMotif.py ./SNP_peak_overlap_m=5.tsv ./matrix.pwm ./HARS.gff /path/hg19/wg.fa ./ -AR ./gARs.tsv`

The results will be output to the designated output directory into a file ASB_results.html. The file ./ASB_p-values.tsv will contain the significant input SNPs (in ./SNP_peak_overlap_m=5.tsv) with their corresponding p-values.

[Back to top](#table-of-contents)
***

# 4. Input file format specifications

NOTE! PeakXus assumes that chromosome naming convention in input fastq and bam files is "chr1" and "chrX" instead of "1" and "X".

## Unaligned reads

PeakXus only accepts unaligned reads in fastq-format https://en.wikipedia.org/wiki/FASTQ_format .

[Back to top](#table-of-contents)

## Aligned reads

PeakXus only accepts aligned reads as sorted and indexed bam-files https://samtools.github.io/hts-specs/SAMv1.pdf .

[Back to top](#table-of-contents)

## UMI-labels

UMI-labels must be provided in a tab-separated file where the first column is the label identifier and the second column the actual sequence, for example: 

```
BC1    ACGT
BC2    CGTA
BC3    GTAC
BC4    TACG
```
[Back to top](#table-of-contents)  

## Chromosome names and sizes

Chromosome names and sizes must be provided in a tab-separated file where the first column is the chromosome name and the second column is the corresponding chromosome size, for example:

```
chr1	249250621
chr2	243199373
chr3	198022430
```

[Back to top](#table-of-contents)  

## HARS locations

HARS (High-Affinity Recognition Sequence) locations must be provided in gff-format https://en.wikipedia.org/wiki/General_feature_format . A good software for scanning the reference genome for hits to a given PWM (Position Weight Matrix) is for example MOODS https://www.cs.helsinki.fi/group/pssmfind/ .

[Back to top](#table-of-contents)

## SNP calls

SNP-calls must be provided in VCF-format https://en.wikipedia.org/wiki/Variant_Call_Format .

[Back to top](#table-of-contents)

## genomic Allelic Ratios (gARs)

Genomic Allelic Ratios are input to for SNPEffectToMotif.py in a simple tab-separated file. The columns of the file are: chromosome, genomic position of the SNP, SNP-id, reference allele unique read count, alternate allele unique read count. So the file looks for example like:

```
chr10	119796	rs7089857	79	83
chr10	119812	rs11253280	104	71
chr10	119893	rs4881493	95	67
chr10	119894	rs4881494	92	72
chr10	122613	rs10795291	30	11
chr10	334063	rs3131998	28	40
chr10	835015	rs34278722	67	80
chr10	835167	rs35967867	79	77
chr10	835542	rs72776479	95	93
chr10	856385	rs78496140	61	52
```

[Back to top](#table-of-contents)
***

# 5. Output description

## Peak calling

### A tab-separated file containing the called peaks

The file all_transition_points.igv contains all the called peaks sorted by the genomic coordinate. This file is tab-delimited and the columns of the file are following:

**chromosome** = chromosome name

**start** = left border of the peak

**end** = right border of the peak

**id** = peak id

**signal** = signal read count between the peak borders i.e. the expression inside parenthesis in Equation 3 in the PeakXus article

**p-value** = p-value of the peak

**score** = peak score, i.e. Equation 3 in the PeakXus article

**FDR** = False Discovery Rate as calculated using the Benjamini-Hochberg procedure

### Graphical output

![Figure 1](https://github.com/hartonen/PeakXus/blob/master/help_figures/summary.png)  
Figure 1.

The most important results from PeakXus are assembled to the PeakXus_results.html report that is generated to the output directory after a successful PeakXus run. First section of the html-output summarises the quality control results. As seen from Figure 1, the total number of reported peaks, reads and UMIs are reported along with links to output from FastQC and MEME. Also the best-scoring MEME motif is shown directly for quick inspection of the quality of the called peaks.

![Figure 2](https://github.com/hartonen/PeakXus/blob/master/help_figures/peak_size_statistics.png)  
Figure 2.

The second section contains two plots that describe the sizes of the peaks found. The leftmost plot in Figure 2 shows the distribution of peak scores across all reported peaks and the rightmost plot the distribution of total number of UMIs (or reads if UMIs are not used in peak calling) that point towards the peak summit. This essentially describes how many unique molecules constitute a given peak.

![Figure 3](https://github.com/hartonen/PeakXus/blob/master/help_figures/histogram_of_umi_counts.png)  
Figure 3.

The third section shows histograms of UMI-counts (or read counts if UMIs are not used) per position for the input reads separately for each strand (Figure 3). If there is a significant number of positions where the number of distinct UMIs is close to the maximum number of possible distinct UMIs, the labels are saturated meaning that there is not enough UMI-labels to observe all unique molecules from the library. In the example shown in Figure 3 the labels are far from being saturated as there are 1024 different UMI-labels used in the corresponding experiment.

![Figure 4 a)](https://github.com/hartonen/PeakXus/blob/master/help_figures/breakdown_of_top_1000_peaks_1.png)  
Figure 4a.

![Figure 4 b)](https://github.com/hartonen/PeakXus/blob/master/help_figures/breakdown_of_top_1000_peaks_2.png)  
Figure 4b.

The fourth section shows by default the average shape of the UMI (or read if UMIs are not used) 5'-end count distributions around the top 1000 peaks. This number can be changed by giving the desired number of shown peaks as an input with the --N4 input parameter. By default two plots are produced and examples of these can be seen in Figure 4 a). The leftmost plot shows the average 5'-end count centred to the peak middle position and the rightmost plot shows all of the top 1000 peaks as a heatmap. Red color corresponds to sense strand 5'-end counts and blue to antisense strand. If the High-Affinity Recognition Sequence (HARS) locations are provided as an input, two more plots are produced to this section. Examples of these are shown in Figure 4 b). The leftmost plot now shows the average 5'-end count distribution of top 1000 (by default) peaks that overlap with an HARS oriented so that the 5'-side of the motif is always on the left. The green shading indicates the width of the HARS. The red and blue shadings correspond to half of the standard deviation over the top 1000 peaks. The rightmost plot shows these same peaks as a heatmap. Explanation for the red and blue curves is shown in Table 1.

| High affinity site on ’+’-strand | High affinity site on ’-’-strand |
| :------------- |:-------------|
| ’+’-strand density: 0 1 1 2 0 2 | ’+’-strand density: 0 1 1 2 0 2 |
| ’-’-strand density: 0 0 1 2 2 1 | ’-’-strand density: 0 0 1 2 2 1 |
| Red curve: 0 1 1 2 0 2 | Red curve: 1 2 2 1 0 0 |
| Blue curve: 0 0 1 2 2 1 | Blue curve: 2 0 2 1 1 0 |  
Table 1. Example clarifying the orientation of HARS-sites in Figure 4 b). When the HARS-site is on the ’+’ strand, the read counts are drawn as they are. When the HARS-site is on the ’-’-strand, read counts from the corresponding peak are reversed and strandedness flipped.

![Figure 5](https://github.com/hartonen/PeakXus/blob/master/help_figures/peak_positioning_relative_to_pwm_hits.png)  
Figure 5.

The fifth section is only output if the HARS locations are given as an input. Here the leftmost plot shows how many of the peaks in total overlap with an HARS. The right hand side plots show how far from the nearest HARS the peaks are. The input parameters used to produce the results are then summarised at the bottom of the html-report. An example html-report can be seen in example/PeakXus_results.html.

### Other output files

In addition to the figures embedded into the html-report, PeakXus also produces these output files to the designated output directory:

**all_transition_points_no_fdr.igv** = an igv-file similar to all_transition_points.igv but without the FDRs.

**all_transition_points_no_fdr_nofilter.igv** = an igv-file containing also the peaks that overlap with a blacklisted genome region (only produced if --blacklist input flag is given).

**5primeCoverage\_\*.igv** = igv-files for viewing the UMI (or read if UMIs are not used) 5'-end count distributions for '+' and '-' strands separately.

**Centroid\*\_top\_\*.png** = Average UMI (or read if UMIs are not used) 5'-end
 count distributions around the centroids of the clusters discovered with k-medoids clustering from the top 1000 (default) peaks.

**Heatmap\_top\_\*cluster\*.png** = Heatmaps of the clusters discovered with k-medoids clustering from the top 1000 (default) peaks.

**peaks_with_pwm_hit_*.igv** = An igv-file containing all the peaks that overlap with an HARS. This is naturally only output if the locations of HARS-sites are given as input.

**top*_peaks.fasta** = Sequences around the top 1000 (default) peaks centred at the middle position of the peak. This is used as an input for MEME.

If you wish to produce any of these figures with different parameter values you do not need to run the peak calling again, all of the scripts can also be run on their own. The scripts used to produce the PeakXus graphical output are:

**BamToStrandSpecific5PrimeCoverage.py** = Plots in Figure 2.

**cumul\_peak\_dist\_from\_motif.py** = The right hand side plot in Figure 5.

**fancyResults6\_lowMem.py** = Plots in Figures 1, 4 a) and 4 b).

**motifsPerPeak.py** = The left hand side plot in Figure 5.

The documentation of these scripts can be seen by typing the script name followed with -h.

[Back to top](#table-of-contents)

## Allele specific binding analysis

**testASB.py**

This script writes its output to the screen in a tab-separated format. The columns are chromosome name, SNP location, SNP-id, locations of peak borders, reference allele, alternate allele, number of UMIs with reference allele, number of UMIs with alternate allele, number of reads with reference allele and number of reads with alternate allele. An example of the output is shown below:

```
#chrom	location	SNP_id	peak_location	REF_allele	ALT_allele	N_REF	N_ALT	allreads_REF	allreads_ALT
chr13	21517888	rs3858747	21517841.0-21517894.0	C	A	44.0	52.0	98.0	138.0	
chr13	25268417	rs9553420	25268422.0-25268451.0	G	A	34.0	23.0	83.0	59.0	
chr13	25268445	rs9553421	25268422.0-25268451.0	G	A	21.0	16.0	51.0	38.0	
chr13	26760812	rs9553760	26760780.0-26760820.0	A	G	65.0	42.0	168.0	82.0	
``` 

**SNPEffectToMotif.py**

This script produces an HTML-report of the results of the analysis of SNPs that overlap both with a peak and an HARS. This report is saved to the designated output directory under the name ASB_results.html. Figure 6 shows an example of this report. This script will also output the SNP-locations with significant allele specific binding into a file ASB_p-values.tsv to the designated output directory. Format of this file is the same as the format of the output from testASB.py with the exception that one more column is added containing the p-values.

![Figure 6](https://github.com/hartonen/PeakXus/blob/master/help_figures/asb_results.png)
Figure 6.

The report shows the total number of SNPs that overlap with a peak and the total number of SNPs that overlap both with a peak and an HARS. The left hand side plot shows the reference allele ratio (UMI count with reference allele divided by the total UMI count at the locus) as a function of the affinity change in the HARS induced by the SNP. In the right hand side plot, y-axis is the negative logarithm of the p-value from the test used to test allele specificity (the Audic-Claverie test by default). Red dots represent SNPs where alternate allele creates a CG-site to the sequence but reference does not. Yellow dots represent SNPs where sequence with reference allele has an extra CG. Other SNPs are black.

[Back to top](#table-of-contents)

# 6. CPU time and memory consumption

The following CPU time and memory consumption reports are directional and are based on a single run of the program. All the scripts in this package are tested ONLY on a computer running ubuntu 14.04 LTS with 64 GB of memory and two Intel® Xeon(R) CPU E5-2650 v2 @ 2.60GHz processors. Resource consumption was measured with /usr/bin/time

## PeakXus.py

Resource consumption of PeakXus.py when running example 1:

```
Elapsed (wall clock) time (h:mm:ss or m:ss): 53:07.57
Maximum resident set size (kbytes): 11907128
```

## testASB.py

Resource consumption of testASB.py when run with 114264546 input SNPs, 80806 peaks and 47273279 mapping reads, with 22 parallel processes:

```
Elapsed (wall clock) time (h:mm:ss or m:ss): 10:17.26
Maximum resident set size (kbytes): 125896
```

[Back to top](#table-of-contents)
***
