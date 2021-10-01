## What is genome assembly?

Given the [characteristics and read lengths](https://github.com/sivico26/Genome-assembly-crash-course/wiki/QC-data) that we can sequence with the different technologies, it is clear that we are currently unable to sequence entire genomes* for most organisms. In fact, we have to adapt our samples to what sequencing machines can handle (This is especially true for short-read technologies).

So what do we do to sequence entire genomes given that we can not actually sequence genomes? Well, we can not sequence genomes, but we can sequence fragments of nucleotides. We end up using a technique called _Whole Genome Shotgun Secuencing_. The shotgun technique, as its name suggests, basically consists in tearing apart the DNA of our precious sample to convert the genome into _fragments_ small enough to be sequenced. One important aspect of this process is that it has to be as *random* as possible (more on this later). This is usually achieved with physical methods such as mechanical shearing.

The right part of the figure below illustrates the shotgun technique (The left part illustrates the Hierarchical sequencing technique, which was used to sequence the human genome for the first time, but that is a topic for another day given that the technique is not used nowadays):

<img src="https://www.pnas.org/content/pnas/99/6/3712/F1.large.jpg" alt="Sequencing techniques" width="600"/>

After using the Shotgun technique and sequencing our sheared sample, we end up with reads that represent _fragments_ from _any part_ of our genome. The process of taking these pieces and putting them together in an _appropriate_ way is what we call **genome assembly**.

***

###### *Actually, it has been done for some viruses, although that does actually count, right?. Philosophical debates aside, from current technology and developments, it seems likely that we are going to start sequencing entire bacterial genomes in the following years (remember that Nanopore has already produced Mb read lengths).

## How do we assemble genomes? 

Genome assembly is computationally a hard process (literally, it falls into the NP-hard complexity category). We could very well go into the algorithmics of this problem but that is not the focus of this crash course. There is a couple of points I want to highlight though:

- Assemblers, work using kmers ()

