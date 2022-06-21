> The general workflow-usage instructions for GeneLab's metagenomics processing workflow can be found [here](https://github.com/asaravia-butler/GeneLab_Data_Processing/blob/mikes-branch/Metagenomics/Illumina/workflow-usage.md). On our server, we already have `genelab-utils` installed, so we will be skipping that step below.


# Running the test dataset

## Making and going to a location
After we connect to our server, we want to go somewhere that has the space for this. Let's make this directory based on our username. The program `whoami` will return our username, so we make a directory and change into it like so:

```bash
mkdir -p /data2/$(whoami)/metagenomics-wf-test
cd /data2/$(whoami)/metagenomics-wf-test
```

> If the `$(whoami)` syntax is confusing, it might help to revisit [this part](https://astrobiomike.github.io/unix/for-loops#looping-through-lines-of-a-file) of the Unix crash course 👍 

## Getting the workflow
Now we want to pull the workflow to our location, the `genelab-utils` package has a program to do that for us. So first we are activating that environment, and then downloading the workflow:

```bash
conda activate genelab-utils
GL-get-Illumina-metagenomics-wf
```

## Getting the test data
Here we are using a program in the same toolset to download the test data:

```bash
GL-get-Illumina-metagenomics-test-data
```

After a minute or so that should finish and give us our prompt back. We need a file that has the unique portion of the sample names, so we are creating one here:

```bash
ls *_R1_*.gz | cut -f 1 -d "_" > unique-sample-IDs.txt

# we can look at that file like so
head unique-sample-IDs.txt
```

> If that looks confusing, it would help to revisit the [Redirectors and wildcards](https://astrobiomike.github.io/unix/wild-redirectors) and [Six glorious commands](https://astrobiomike.github.io/unix/six-glorious-commands) page of the Unix crash course 👍 

Now, we are making a new directory and moving them in there:

```bash
mkdir starting-reads
mv *.gz starting-reads/
```

## Modifying the configuration file
In the workflow directory we downloaded above, "Illumina-metagenomics-workflow", there is a config.yaml file that we need to adjust for our current setup. In this case, this will include changing "raw_reads_dir", "REF_DB_ROOT_DIR", and "gtdb_tk_scratch_location". Our reads are up one level and in the directory we made above; the "REF_DB_ROOT_DIR" for this system should be set to `/data3/Data_Processing/mlee/ref-dbs/`; and we want to add a directory to the "gtdb_tk_scratch_location"; anything will work, but we'll use `gtdb-scratch`.

> We can use `nano` to do this, revisit the `nano` section from the Unix crash course [here](https://astrobiomike.github.io/unix/working-with-files-and-dirs#a-terminal-text-editor) if needed. And to exit and save `nano`, we can press `ctrl + x`, followed by `y` to save, then hitting `return` to keep the same name and exit. 

```bash
cd Illumina-metagenomics-workflow/
# making the directory we are going to specify for gtdb_tk_scratch_location
mkdir gtdb-scratch
# opening the config.yaml file to edit
nano config.yaml
```

Find and change the values for the three variables noted above, maintaining the format you see in the yaml file, and then exit and save `nano` as noted above.

## Running the workflow
Even though this is a small test dataset of just two samples, this will still take awhile to run. So we are going to run it in a `screen` so we are able to disconnect and reconnect without causing any problems. 

> If needed, revisit the `screen` introduction page [here](https://astrobiomike.github.io/unix/screen-intro).

First we are copying over our unique-sample-IDs.txt file from one directory above us:

```bash
cp ../unique-sample-IDs.txt .
```

> See [this section](https://astrobiomike.github.io/unix/working-with-files-and-dirs#copying-moving-and-renaming-files) if wanting a reminder on how `cp` works or what the `.` means.

Now we are starting our `screen` session, here naming it "MG-test":

```bash
screen -R MG-test
```

After hitting enter, we'll have our usual prompt back in a clean terminal. Notice our prompt is slightly different at the front, because we are no longer in the `genelab-utils` environment. So we need to activate that in this new session:

```bash
conda activate genelab-utils
```

We can first do a dry-run of the workflow, which will give us an error if there are any problems it can detect: 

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

And it will begin running. This might take about 3 hours, so we can disconnect from the `screen` we started by pressing `ctrl + a`, releasing them, then pressing `d`. 

We can check for the `screen` with:

```bash
screen -ls
```

And we can reconnect to it with:

```bash
screen -R MG-test
```

So long as that's what we named it above.


## After the workflow completes
When it's done, in the `screen` session, you should see that it is no longer running jobs, it says complete at the bottom, and it gave the normal prompt back. If there was an error somewhere, it will tell you and it will have stopped there. 

If there were no errors and it finished successfully, we can close the `screen` session by typing `exit`. 

If there was an error, we should leave the `screen` session so we keep that text, and let me know so we can look at it together 👍 
