If we only have short reads, the flaw that we are going to see in our assemblies is that they will _very_ fragmented. How much fragmentation depends on the complexity of the genome. 

There is a whole generation of assemblers for short read assembly (_e.g._ Abyss, Minia, Discovar de Novo, Allpaths-LG Velvet, SoapDeNovo). From those, if your genome is not too big, [Spades](https://github.com/ablab/spades) is in most cases close to the best option. 

Remember that 2nd generation short-reads excel by their high quality (low errors). So ensure that is the case with the data doing some preprocessing if necessary. Short reads tend to downgrade their quality at the tails. If this is the case for your reads, consider trimming those bases by quality. There are other ways (such as error correction and merging), but trimming is the easiest and usually works well.

To run Spades with our short reads:

```
mkdir -p assembly/Short_assembly_spades


## Adjust the threads to your machine
threads=8

## If using the raw reads
pe1="data/M_xanthus/Illumina/SRR15634574_1.fastq.gz"
pe2="data/M_xanthus/Illumina/SRR15634574_1.fastq.gz"
out="assembly/Short_assembly_spades/short_assembly_raw"

## If using trimmed reads
pe1="Trimmed_data/Illumina/m_xan1.fastq.gz" 
pe2="Trimmed_data/Illumina/m_xan2.fastq.gz" 
out="assembly/Short_assembly_spades/short_assembly_trimmed"

## Running Spades
spades.py -t $threads --isolate -1 $pe1 -2 $pe2 -o $out
```

Use `--isolate` only if you have high coverage. `-1` and `-2` are used to specify the forward and reverse reads.

The output directory is going to contain several files, from which `scaffolds.fasta` is the final assembly and `assembly_graph_with_scaffolds.gfa` is the assembly graph where the assembly comes from. The graph can be visualized with [Bandage](https://github.com/rrwick/Bandage/wiki)
