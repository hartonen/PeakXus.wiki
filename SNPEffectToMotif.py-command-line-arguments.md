[Back to main page](https://github.com/hartonen/PeakXus/wiki)
```
usage: SNPEffectToMotif.py [-h] [-p P] [-s S] [-t T] [-AR AR] [-m M] [-f F]
                           [--reads {0,1}] [--legend LEGEND] [--nocolor {0,1}]
                           [--imprintfile IMPRINTFILE] [--test {1,2}]
                           asbfile freqmatrix motiffile refgenome outdir
```
```
positional arguments:
  asbfile               Full path to asb-analysis results file (i.e. the
                        output from testASB.py).
  freqmatrix            Full path to the frequency matrix file, i.e. the file
                        containing the PWM.
  motiffile             Full path to file containing the high affinity
                        recognition sequence locations in gff-format.
  refgenome             Full path to the reference genome in fasta-format.
  outdir                Full path to output directory.
```
```
optional arguments:
  -h, --help            show this help message and exit
  -p P                  Pseudocount for generating the PFM.
  -s S                  Motif/HARS size.
  -t T                  P-value threshold for ASB calls (default=0.01).
  -AR AR                Full path to a file containing the local genomic
                        allelic ratios (gARs) for all input SNPs. If not
                        provided, the gAR is assumed to be 0.5 for all
                        locations.
  -m M                  Maximum distance for a SNP from a peak edge for it to
                        be considered to overlap with a peak (default=5 bps).
  --reads {0,1}         1 if calculating the p-values for pure read counts, 0
                        if usign UMI-counts (0=default).
  --legend LEGEND       Legend to the figures.
  --nocolor {0,1}       1 if otput is not color coded, when 0, the color
                        coding is such that SNPs where the alterante allele
                        introduces an extra CG are colored red and SNPs where
                        the reference allele has an extra CG are colored
                        yellow (0=default).
  --imprintfile IMPRINTFILE
                        This can be used to provide an additional bed-file
                        containing a list of imprinting control regions whose
                        overlap is tested against the ASB significant
                        SNPs.(default=None)
  --test {1,2}          1=binomial test, 2=Audic-Claverie test (2=default).
```
[Back to main page](https://github.com/hartonen/PeakXus/wiki)