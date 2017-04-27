[Back to main page](https://github.com/hartonen/PeakXus/wiki)
```
usage: PeakXus.py [-h] [--UMIs UMIS] [--matrixhits MATRIXHITS]
                  [--blacklist BLACKLIST] [--skip0 {0,1}]
                  [--adapters1 ADAPTERS1 [ADAPTERS1 ...]] [--genome2 GENOME2]
                  [--B2 B2] [--q2 Q2] [--t2 T2] [--w3 W3] [--l_l3 L_L3]
                  [--l3 L3] [--b3 B3] [--s3 S3] [--n3 N3] [--p3 P3] [--N4 N4]
                  [--m4 M4] [--w4 W4] [--e4 E4] [--n4 N4] [--k4 K4] [--S4 S4]
                  [--ms4 MS4] [--ml4 ML4] [--m5 M5] [--o5 O5]
                  [--title5 TITLE5] [--l6 L6] [--m6 M6] [--N6 N6]
                  [--center6 CENTER6] [-v VERBOSITY] [--wg7 WG7]
                  [--minw7 MINW7] [--maxw7 MAXW7] [--p7 P7]
                  fastq outdir chromnames
```

```
positional arguments:
  fastq                 Full path to the input fastq/bam-file. If input is a
                        bam-file, alignment-step is skipped and the pipeline
                        starts straight from peak calling. File type is
                        determined based on the file name extension.
  outdir                Full path to output directory. This has to exist and
                        be writable!.
  chromnames            Full path to a file containing chromosome names and
                        sizes each chromosome on its own line, name and size
                        separated by tab. Notice that chromosome names should
                        must the convention chr1,chr2,... instead of 1,2...
```

```
optional arguments:
  -h, --help            show this help message and exit
  --UMIs UMIS           Full path to a file containing all UMI-labels. The
                        file should have two tab-separated columns, first is
                        the UMI name (e.g. BC1) and second is the actual label
                        sequence (e.g. ATTAG). If this argument is not
                        provided, UMIs are not used in the analysis.
  --matrixhits MATRIXHITS
                        Full path to a gff-file containing the locations of
                        the HARS sites (High-Affinity Recognition Sequence) in
                        the appropropriate reference genome. If this file is
                        not provided, part of the results are not calculated.
  --blacklist BLACKLIST
                        Full path to a bed-file containing the start and end
                        coordinates of blacklisted genomic regions. Peaks
                        overlapping these regions are filtered out from the
                        results if blacklist is given.
  -v VERBOSITY, --verbosity VERBOSITY
                        1 (default) if progress is printed to screen, 0
                        otherwise.
```
```
0. FASTQC:
  These arguments are passed to the FastQC-tool.

  --skip0 {0,1}         If 1, FastQC-analysis will be skipped (default=0).
```
```
1. CUTADAPT:
  These arguments are passed to the Cutadapt-tool for trimming adapters from the
  ends of reads from the input fastq-file. This option is not available for
  bam-files.

  --adapters1 ADAPTERS1 [ADAPTERS1 ...]
                        Adapter-sequences trimmed from the ends of reads using
                        Cutadatp. If not provided, this step is skipped.
```
```
2. BWA:
  These arguments are passed to the bwa aln-algorithm for aligning the reads to
  the chosen reference genome.

  --genome2 GENOME2     Full path to the reference genome index. This is a
                        mandatory parameter for fastq-input!
  --B2 B2               Length of UMI-labels in bps.
  --q2 Q2               Quality threshold for base calls (default=20).
  --t2 T2               Number of parallel processes used by the aligner
                        (default=1).

```
```
3. PEAKXUS:
  These arguments are passed to the PeakXus-peak caller.

  --w3 W3               Width of the window around the 5'-end of a candidate
                        peak. (default=5).
  --l_l3 L_L3           l_limit is the largest allowed width for a peak
                        (default=60).
  --l3 L3               Length of the UMI-labels used (default=5).
  --b3 B3               Threshold p-value for background model (default=0.05).
  --s3 S3               Width of a sliding window used in averaging density of
                        5' ends of reads. This should be an odd number
                        (default=1).
  --n3 N3               Number of parallel processes used in calculating
                        significance of peaks (default=1).
  --p3 P3               Pseudocount added to each position when testing
                        significance of candidate peaks (default=1.0).
```
```
4. READ COUNT PROFILE FIGURES:
  These arguments are passed to a script that plots figures detailing the read
  count profiles around called peaks. Some of the figures are not produced if
  --matrixhits argument is not given.

  --N4 N4               Number of top peaks considered (default=1000).
  --m4 M4               Maximum distance between peak and motif for them to be
                        considered to overlap (default=10).
  --w4 W4               Width of the plotted region around the peak in
                        heatmaps (default=100 bps).
  --e4 E4               Experiment name for plot titles.
  --n4 N4               Number of parallel processes used in clustering the
                        peaks (default=1).
  --k4 K4               Number of clusters for k-means clustering (default=4).
  --S4 S4               Window size used in calculating read distributions
                        (default=1).
  --ms4 MS4             Start position of the HARS when coordinate of the
                        center of the HARS is 0 (default=-8).
  --ml4 ML4             Motif length (default=17).
```
```
5. ANALYSIS OF OVERLAP BETWEEN PEAKS AND HARS-SITES:
  These arguments are passed to a script that calculates the number of peaks that
  overlap with a TF-specific high-affinity binding sequence. These results are
  not calculated if --matrixhits argument is not given.

  --m5 M5               Maximum distance from peak summit to motif center.
                        (default=20).
  --o5 O5               If 1, each motif is only counted matching to one peak,
                        if 0, there is no limit (default=1).
  --title5 TITLE5       Figure title.
```
```
6. ANALYSIS OF PEAK LOCALIZATION ACCURACY:
  These arguments are passed to a script that calculates the distances of called
  peaks from TF-specific high-affinity binding sequences. These results are not
  calculated if --matrixhits argument is not given.

  --l6 L6, --legend L6  Figure legend.
  --m6 M6               Maximum distance between peak and motif, i.e. the end
                        point of the x-axis (default=100).
  --N6 N6               Number of top peaks considered (default=1000).
  --center6 CENTER6     If 1, only center to center distances calculated,
                        otherwise also left edge to left edge, and right edge
                        to right edge plots are produced (default=0).
```
```
7. MEME:
  These arguments are passed to MEME for motif enrichment analysis.

  --wg7 WG7             Full path to reference genome file in fasta-format,
                        this is mandatory for MEME analysis to be run!
  --minw7 MINW7         Minimun motif width (default=4).
  --maxw7 MAXW7         Maximum motif width (default=50).
  --p7 P7               Use parallel version with <p> (default=1) processors.

```
[Back to main page](https://github.com/hartonen/PeakXus/wiki)