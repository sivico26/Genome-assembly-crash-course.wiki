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

- There are two main algorithms: de Bruijn graph and OLC (Overlap, Layout, Consensus). Most assemblers are built over one of these.
- One key parameter for assemblers is `k`, which is the Kmer length to use (remember from [genome profiling](https://github.com/sivico26/Genome-assembly-crash-course/wiki/Genome-Profiling)?). There is an intimate relation between `k` and the specificity/coverage the assembler can work with (## expand on this later). 

We are going to focus on the strategies that will allow us to leverage the different technologies characteristics to get a good assembly. But before that, let us examine the problem a little deeper.

### Why is genome assembly hard?

Let us put the problem this way:

> We are trying to reconstruct the genome of an organism with _short_ and _erroneous_ reads that we do not where they came from

Why is that difficult? Well, there are:

- __Biological reasons:__ Genomes are weird (some more than others). High ploidies, heterozygosity, and repeats are some of the obstacles (## Expand on this (?)).
- __Sequencing reasons:__ Sequencing is not perfect, there are errors and limitations, and sometimes they are not as random as we would like. Also, big genomes require plenty of sequencing → $$$
- __Computational reasons:__ The bigger the genomes the harder longer it takes to compute a reasonable assembly for them, which hinders optimization. More complex genomes tend to dodge assemblers' heuristics more, which requires optimization. A big and complex genome is sometimes unfeasible to tackle. 
- __Accuracy reasons:__ It is hard to evaluate the correctness of an assembly given the eternal technical/biological dilemma in bioinformatics (more on that later). 

### What do we need to assemble a genome?

Fortunately for us, there is a recipe to get a good genome assembly. Very broadly speaking, we need: (## expand on this later) 

- Long _enough_ reads to cover and disambiguate repeats.
- Low _enough_ errors to ease the distinction between technical/biological variation.
- High _enough_ coverages to cover all the regions of the genome.

What is _enough_ in each case? Well, that is hard to say in itself, it depends a lot on the genome we are dealing with. Plant genomes are infamous for being especially demanding regarding the _enough_. 

The question now is, can we cover this recipe with our technologies? Very broadly:

| Generation | Long reads | Low errors | High coverage | 
| ---------- | ---------- | ---------- | ------------- |
|   2nd  |  ×   |  Yes  |   Yes  | 
|   3rd  | Yes  |   ×   |   Yes  | 
|   4th  | Yes  |  Yes  |    ?   | 

This basically means that we need to combine technologies or we are going to struggle with one of the elements of the recipe. The closest to cover all the elements of the recipe by itself is the "4th" generation: It is certainly possible to get a high coverage, but it is much more expensive compared to previous generations (That is why the `?`).

### Assembly strategies

Here it is a reference to think about strategies to combine different technologies (supposing you start with both short and long reads). The idea is to arrive at __Good quality contiguous genome__. 

<img src="https://github.com/sivico26/Genome-assembly-crash-course/blob/main/assembly_strategies.png" alt="Estrategies" />


