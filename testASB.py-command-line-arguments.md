[Back to main page](https://github.com/hartonen/PeakXus/wiki)
```
usage: testASB.py [-h] [-s {0,1,2,3}] [-m M] [-p P] [-N N] [-n N] [-g G]
                  [--nofilter {0,1}]
                  peakfile readfile umifile snpfile [snpfile ...]
```
```
positional arguments:
  peakfile          Full path to an igv-file containing the called peaks.
  readfile          Full path to the bam-file used as input for peak calling.
  umifile           Full path to the file containing the UMI-labels for the
                    input bam-file each label on its own row.
  snpfile           Full path to a vcf-file containing the SNPs. Either one
                    file containing all SNPs or one file for each chromosome.
```
```
optional arguments:
  -h, --help        show this help message and exit
  -s {0,1,2,3}      Sorting order of peaks, 0=score(default), 1=statistics,
                    2=signal, 3=p-value.
  -m M              Maximum distance for a SNP from a peak edge for it to be
                    considered to overlap with a peak (default=5 bps).
  -n N              Number of parallel processes used (default=1).
  --nofilter {0,1}  If 1, locations with 0 reads on either of the alleles are
                    included to the output, if 0 these locations are filtered
                    out (default=0).
  -l L              Length of the UMI-labels used (default=5 bps).
```
[Back to main page](https://github.com/hartonen/PeakXus/wiki)