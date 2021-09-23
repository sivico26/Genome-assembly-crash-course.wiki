### What is and Genome profiling?

Genome profiling is a set of techniques that allows analyzing genomes _without_ doing assembling them. This means that Genome profiling can be done _before_ doing any assembly.

### Why bother doing Genome profiling?

Most of the time, genome assembly is computationally very intensive and requires optimization. Genome profiling allows us to make inferences about the genome without assembling it. This is useful because we know faster certain characteristics of our genome. More importantly, knowing those characteristics beforehand can help to __guide the assembly process and assess the results__.

### How does it work? 

Most Genome profiling techniques rely on kmer spectra analysis. In short, a kmer counting tool (like `KMC`) is used to decompose the raw reads into kmers and count them. A histogram created from these counts is known as the Kmer-spectra, and is quite specific for a given genome and library preparation. Because of this, we can use this histogram to model and infer some characteristics of the genome. The modeling can be performed with tools like [GenomeScope2](http://qb.cshl.edu/genomescope/genomescope2.0/)

<img src="https://pbs.twimg.com/media/EC_rHE7XYAAPgyU.png" alt="drawing" width="500"/>

To count kmers and generate the histogram:
```
mkdir -p genome_profiling
cd genome_profiling
ls data/M_xanthus/Illumina/* > FILES
mkdir tmp
## Adjust memory and threads according to your machine
threads=4
mem=8
kmc -k21 -t$threads -m$mem -ci1 -cs100000 @FILES kmer_counts tmp
kmc_tools -t$threads transform kmer_counts -cx100000 histogram kmer_k21_raw.hist
```

After generating the histogram, go to [GenomeScope2](http://qb.cshl.edu/genomescope/genomescope2.0/), upload it, and parameterized it according to your sample.