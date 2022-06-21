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

- `input_reads_dir` - the [relative path](https://astrobiomike.github.io/unix/getting-started#absolute-vs-relative-path) to where our reads are located (which is one directory above this workflow directory)
- `input_R1_suffix` and `input_R2_suffix` - look at the starting read files to see what these should be changed to, we what this to be the part after the unique sample IDs
- `REF_DB_ROOT_DIR` - for this system, this should be set to `/data3/Data_Processing/mlee/ref-dbs/`

Remember we can use `nano` to edit the file:

```bash
nano config.yaml
```

Find and change the values for the variables noted above, maintaining the format that you see in the yaml file. Then to exit and save `nano` when finished, we can press `ctrl + x`, followed by `y` to save, then hitting `return` to keep the same name and exit. 

## Running the workflow
This won't take all that long, but it's still safer to run it in a [screen](https://astrobiomike.github.io/unix/screen-intro). So here we are starting a `screen` session called "GLDS-286":

```bash
screen -R GLDS-286
```

We need to reactivate our conda environment because we are in a a new session now:

```bash
conda activate genelab-utils
```

As we did on the [Utilizing GeneLab's metagenomics workflow](utilizing-genelab's-metagenomics-workflow page), we can first do a dry-run of the workflow, which will give us an error if there are any problems it can detect: 

```bash
snakemake --use-conda --conda-prefix ${CONDA_PREFIX}/envs -j 2 -p --dry-run
```

> **Code Breakdown**  
> - `snakemake` - this is our base command, it specifies the program we want to use  
> - `--use-conda` – this specifies to use the conda environments included in the workflow  
> - `--conda-prefix` – this allows us to point to where the needed conda environments should be stored. This ensures it will use the environments that have already been built if they exist already. The value listed here, `${CONDA_PREFIX}/envs`, is the default location for conda environments (the variable `${CONDA_PREFIX}` will be expanded to the appropriate location on whichever system it is run on).  
> - `-j` – this lets us set how many jobs Snakemake should run concurrently (keep in mind that many of the thread and cpu parameters set in the config.yaml file will be multiplied by this)  
> - `-p` – specifies to print out each command being run to the screen  
> - `--dry-run` - specifies to check things and print out everything that would be run, but don't actually do anything  

If it ends with yellow text listing all the jobs, it isn't seeing any problems currently, and we can start the real thing by removing the `--dry-run`:

```bash
snakemake --use-conda --conda-prefix ${CONDA_PREFIX}/envs -j 2 -p
```

And it will begin running. This shouldn't take too long, but like before, we can disconnect from the `screen` we started by pressing `ctrl + a`, releasing them, then pressing `d`. 

And we can check for the `screen` with:

```bash
screen -ls
```

And we can reconnect to it with:

```bash
screen -R GLDS-286
```

So long as that's what we named it above.


## After the workflow completes
When it's done, in the `screen` session, you should see that it is no longer running jobs, it says complete at the bottom, and it gave the normal prompt back. If there was an error somewhere, it will tell you and it will have stopped there. 

If there were no errors and it finished successfully, we can close the `screen` session by typing `exit`. And we rename and then look at the summary output file that was generated, e.g.:

```bash
mv human-removed-reads/Human-read-removal-summary.tsv human-removed-reads/GLDS-286_Human-read-removal-summary.tsv
column -ts $'\t' human-removed-reads/GLDS-286_Human-read-removal-summary.tsv | sed 's/^/# /'
# Sample_ID    Total_fragments_before  Total_fragments_after  Percent_human_reads_removed
# SRR11402514  5664                    5640                   0.43
# SRR11402515  76931                   76632                  0.39
# SRR11402516  34666                   34583                  0.24
# SRR11402517  6399                    6380                   0.30
# SRR11402518  180645                  180540                 0.06
# SRR11402519  23435                   23395                  0.18
# SRR11402520  34491930                34487308               0.02
# SRR11402521  33161036                33158299               0.01
```

That's **a lot** of variation in library depth 😞 

If there was an error, we should leave the `screen` session so we keep that text, and let me know so we can look at it together 👍 
