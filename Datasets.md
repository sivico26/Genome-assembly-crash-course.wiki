Thanks to @thegreatjack for locating these datasets.

We are going to assemble the same genome using different technologies (and strategies) and compare the results. 

The following datasets are relatively small, so the tutorial is not too computationally intensive and should be able to run on a standard laptop. If you are wondering which one to choose, or worry about computational capability, choose _Myxococus xanthus_ (it is smaller).

#### _Myxococcus xanthus_:

- [Illumina](https://www.ncbi.nlm.nih.gov/sra/SRX11931648)
- [Nanopore](https://www.ncbi.nlm.nih.gov/sra/SRX11931649)
- [Hifi](https://www.ncbi.nlm.nih.gov/sra/SRX10808838)

#### _Saccharomyces cerevisiae_:

- [Illumina](https://www.ncbi.nlm.nih.gov/sra/SRX3228530)
- [Pacbio CLR](https://www.ncbi.nlm.nih.gov/sra/?term=SRR10405215)
- [HiFi](https://www.ncbi.nlm.nih.gov/sra/SRX9975856)

To easily download the data, we recommend using [sra-explorer](https://sra-explorer.info/#). There, you can easily look for the accession run(SRR) or experiment(SRX) of each, add them to your collection. When finished, go to saved datasets. There you will found the links that redirect to the data.

You can easily download them using `wget`:

```wget <link>```

We recommend structuring and organizing the data. Make a separate folder for the data, each sample, and each technology. All in all, this should download the data in a structured way:

###### _Myxococcus xanthus_:

```
## Create Folders
mkdir -p data; cd data
mkdir -p M_xanthus; cd M_xanthus
mkdir -p Illumina Nanopore Hifi

## Download Illumina data
cd Illumina
wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR156/074/SRR15634574/SRR15634574_1.fastq.gz
wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR156/074/SRR15634574/SRR15634574_2.fastq.gz

## Download Nanopore data
cd ../Nanopore
wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR156/073/SRR15634573/SRR15634573_1.fastq.gz

## Download Hifi data
cd ../Hifi
wget ftp://ftp.sra.ebi.ac.uk/vol1/run/SRR144/SRR14458708/m54144_201110_143935.subreads.bam
```

###### _Saccharomyces cerevisiae_:

```
## Create Folders
mkdir -p data; cd data
mkdir -p S_cerevisiae; cd S_cerevisiae
mkdir -p Illumina Pacbio Hifi

## Download Illumina data
cd Illumina
wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR611/007/SRR6114117/SRR6114117_1.fastq.gz
wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR611/007/SRR6114117/SRR6114117_2.fastq.gz

## Download Nanopore data
cd ../Pacbio
wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR104/015/SRR10405215/SRR10405215_subreads.fastq.gz

## Download Hifi data
cd ../Hifi ## Broken
wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR135/047/SRR13577847/SRR13577847_subreads.fastq.gz
```

