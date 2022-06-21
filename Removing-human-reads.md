> This page is expected to be followed after having already gone through the [Utilizing GeneLab's metagenomics workflow](utilizing-genelab's-metagenomics-workflow page), as that page has more explanations and links to explanations about some of the fundamentals which won't be included here.

All metagenomics datasets need to be screened against a reference human genome prior to being released on GeneLab. Our workflow for doing that with short reads is available [here](https://github.com/asaravia-butler/GeneLab_Data_Processing/tree/mikes-branch/Metagenomics/Remove_human_reads_from_raw_data), with information on workflow-usage [here](https://github.com/asaravia-butler/GeneLab_Data_Processing/blob/mikes-branch/Metagenomics/Remove_human_reads_from_raw_data/workflow-usage.md). 

This page serves as an outline of how we will do it specifically on the system we are working on, with GLDS-286, prior to processing that dataset.

# Running on [GLDS-286](https://genelab-data.ndc.nasa.gov/genelab/accession/GLDS-286/)

## Making and going to a location

```bash
mkdir -p /data2/$(whoami)/GLDS-286
cd /data2/$(whoami)/GLDS-286
```

## Copying over the starting files

```bash
mkdir starting-reads
cp /data2/Data_Processing/Metagenomics/GLDS-286/starting-reads/*.gz starting-reads/

# peeking in there
ls starting-reads/
```

And making a file holding our unique sample IDs (the unique portion of the read-pair filenames):

```bash
ls starting-reads/*_R1_* | cut -f 2 -d "/" | cut -f 1 -d "_" > unique-sample-IDs.txt

# peeking at it
head unique-sample-IDs.txt
```

> If that looks confusing, it would help to revisit the [Redirectors and wildcards](https://astrobiomike.github.io/unix/wild-redirectors) and [Six glorious commands](https://astrobiomike.github.io/unix/six-glorious-commands) page of the Unix crash course 👍 


## Getting the human-read removal workflow

```bash
conda activate genelab-utils
GL-get-kraken2-human-read-removal-wf
```

Changing into the workflow directory we just downloaded:

```bash
cd remove-human-reads-workflow
# and copying our sample IDs file into here
cp ../unique-sample-IDs.txt .
```

## Modifying the configuration file
This time the things we need to focus on changing are: 

- `input_R1_suffix` and `input_R2_suffix` - look at the starting read files to see what these should be changed to)
- `REF_DB_ROOT_DIR` - for this system, this should be set to `/data3/Data_Processing/mlee/ref-dbs/`

Remember we can use `nano` to edit the file:

```bash
nano config.yaml
```
