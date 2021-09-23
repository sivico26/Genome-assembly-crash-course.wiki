## Getting a Unix-like terminal (for windows users)

You will need a Unix-like terminal for this tutorial. If you use Windows, fortunately, Microsoft developed [WSL](https://ubuntu.com/wsl) which provides a Linux terminal within Windows 10+. If you do not particularly like Ubuntu, there are other distributions you can choose from in the App Store (_e.g._ Debian, Fedora, etc.). 

If you use MacOSx or Linux, you should be good to go.

## Getting Conda

We are going to rely on [conda](https://docs.conda.io/en/latest/) to ease the installation process. Please get a Unix-compatible version (preferably Linux, but OSX should work as well) of either [miniconda](https://docs.conda.io/en/latest/miniconda.html) or [mambaforge](https://mamba.readthedocs.io/en/latest/installation.html), which is, broadly speaking, a faster conda. 

After installation and init, open a new terminal. An indication of your environment should appear now at the start of your prompt (something like `(base)`).

Ensure that conda is available:

```
## or mamba
conda --version
```

After checking that conda is available, configure [Bioconda](https://bioconda.github.io/user/install.html) channels:

```
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
```

## Programs

The programs that we are going to use are the following:

- FastQC
- Fastp
- KMC (alternatively, you can use Jellyfish or any kmer counter)
- GenomeScope2
- Spades
- Flye
- Hifiasm
- Abyss
- Busco
- Merqury
- CCS

Which can be easily installed with the following command:

```{bash}
conda create -n asm_crash -c bioconda fastqc fastp kmc spades flye pbccs hifiasm abyss busco merqury genomescope2
```

Where `asm_crash` is going to be the name of the environment. You can change it for what you like, but ensure to keep it in mind for the rest of the tutorial.

We are installing all the programs together for convenience. The environment is going to be a little bit bulky (_i.e._ big) which is not the best practice. You can choose to split the programs into different environments, but it would be up to you to activate and deactivate those when needed.

Finally activate the environment:

```
conda activate asm_crash
```

Regarding software, you should be good to go.

