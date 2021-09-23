## Generalities
We have three kinds of data each of different generations and characteristics (very broad estimates):

| Generation / Technology | Read lengths | Error rate | QC comment| 
| ---- | ---- | ----- | ----- | 
| 2nd (Illumina) | ~150 bp | ~0.5% | Check Quality | 
| 3rd (Nanopore) | 1kbp - 1 Mbp | 20% - 2% | Check read length distribution | 
| 3rd (Pacbio) | 1kbp - 150 kbp | 15% - 5% | Check read length distribution | 
| "4th" (Pacbio Hifi) | 1 kbp - 20 kbp | 1% - 0.1% | Check Quality, read length distribution | 

Each has its strong and weak points, and the QC will follow accordingly.

### QC Illumina data

There are several programs for this purpose. `FastQC` is a very good one, especially for Illumina data. 

Let us assume we are using the _Myxococcus xanthus_ dataset. To run FastQC on this data you can use:

```{bash}
## Create folder where to put QC results
mkdir -p readsQC/Illumina

## Threads according to your machine
threads=4
fastqc -t $threads data/M_xanthus/Illumina/*.fastq.gz -o readsQC/Illumina
```

The reports will be on `readsQC/Illumina` directory. There will be a report (`*.html`) for each library processed, which can be opened with any web browser of your choice.

#### What about the other technologies?

To check read length distribution [Nanopack](https://github.com/wdecoster/nanopack) or [BBTools](https://jgi.doe.gov/data-and-tools/bbtools/bb-tools-user-guide/) are good options.

