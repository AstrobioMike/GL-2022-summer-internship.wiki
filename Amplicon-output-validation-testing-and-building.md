> Before making any processed data available to the public, GeneLab tries to do some automated validation of the outputs that were produced. This includes checking various things like if the expected files exist, if the expected directory structure is present, and in some cases checking the format of files. A little while back, I wrote standalone programs to do this for amplicon and metagenomics data, but Jonathan Oribello has recently been building a more comprehensive and unified framework for GeneLab ([here](https://github.com/J-81/dp_tools)) to integrate all of its validation programs into one infrastructure.

---

## Installing conda
**If working on our server**, conda is already installed. 

**If working on your own computer**, you will need to have conda installed. Review [this page](https://astrobiomike.github.io/unix/conda-intro) for an introduction to conda, and see [this section](https://astrobiomike.github.io/unix/conda-intro#getting-and-installing-conda) for info on getting and installing conda at the command-line on your own computer. 

**If on a Mac computer, use the Mac download command on that page. If on a windows computer, you first want to install the [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install), and then in that environment download and install the Linux version of conda.**

---

## Installing `genelab-utils`
The current version of the metagenomics validation program is in my [genelab-utils](https://github.com/AstrobioMike/genelab-utils#genelab-utils) package. 

**If working on our server**, this is already installed there.

**If working on your own computer**, you will need to install it with the following (after installing conda as discussed above):

```bash
conda create -n genelab-utils -c conda-forge -c bioconda -c defaults -c astrobiomike genelab-utils=1.0.39
```

Whether working on our local computer or on the server, be sure to activate the `genelab-utils` conda environment like so:

```bash
conda activate genelab-utils
```

---

## Getting mock amplicon output files for testing

**If working on our server**, then change into our appropriate working area first:

```bash
cd /data2/$(whoami)
```

**If working on your own computer**, then go wherever you'd like to be :) 

The following will download, unpack, and move us into a mock metagenomics output directory structure for testing:

```bash
curl -L -o GL-amplicon-output-for-validation-testing.tar.gz https://figshare.com/ndownloader/files/36252156
tar -xzvf GL-amplicon-output-for-validation-testing.tar.gz
cd GL-amplicon-output-for-validation-testing/
```

---

## Running the current validation program
We can see the help menu for the current validation program as follows:

```bash
GL-validate-amplicon -h

# usage: GL-validate-amplicon [-h] -g GLDS_ID -s SAMPLE_NAMES_FILE
#                             [-p OUTPUT_PREFIX] [--primers-already-trimmed]
#                             [--single-ended]
#
# This program validates GeneLab amplicon processed datasets. Hard-coded
# variables that may need to be changed are near the top of the script.
#
# options:
#   -h, --help            show this help message and exit
#   -p OUTPUT_PREFIX, --output-prefix OUTPUT_PREFIX
#                         Output file prefix if there is one
#   --primers-already-trimmed
#                         Add this flag if primers were trimmed prior to GeneLab
#                         processing, therefore there are no trimmed sequence
#                         data.
#   --single-ended        Add this flag if data are single-end sequencing.
#
# required arguments:
#   -g GLDS_ID, --GLDS-ID GLDS_ID
#                         GLDS ID (e.g. "GLDS-276")
#   -s SAMPLE_NAMES_FILE, --sample-names-file SAMPLE_NAMES_FILE
#                         Single-column file with unique sample names
```

All we need to provide to run it on this mock output data is a `-g` argument (typically this is to specify the GLDS #, but we'll just put in "test"), and file holding the unique sample IDs that we pass to the `-s` argument:

```bash
GL-validate-amplicon -g TEST -s unique-sample-IDs.txt
```

And without messing with anything, that will just give us back a message saying the validation completed successfully. 

---

## Getting a copy of the current validation program
When starting to break these checks apart into pieces to re-write them in a fashion that fits with Jonathan's infrastructure (as we start discussing on [this page](Working-towards-Jonathan's-validation-structure)), it might be helpful to easily grab a copy of the program. Here is one way we can do that from the command line, but downloading it where it is stored on github:

```bash
curl -LO https://raw.githubusercontent.com/AstrobioMike/genelab-utils/main/GL-validate-amplicon
```

---
---