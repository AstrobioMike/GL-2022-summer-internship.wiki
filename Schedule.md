---
> The primary goals of this project are to: develop an understanding of amplicon and metagenomics sequencing; become familiar with how GeneLab processes these datatypes; process some GeneLab datasets; help create functions (in python) for validating the outputs that will be integrated into GeneLab's larger developing V+V system; and to iron out the initial code for adding in additional functionality to GeneLab's standard processing of metagenomics data (generating coverage info for dereplicated MAGs across all samples). This schedule is open to changing throughout the summer 👍 
---

* [Week 1 (8-Jun – 10-Jun)](#week-1)  
* [Week 2 (13-Jun – 17-Jun)](#week-2)  
* [Week 3 (20-Jun – 24-Jun)](#week-3)  
* [Week 4 (27-Jun – 1-Jul)](#week-4)  
* [Week 5 (4-Jul – 8-Jul)](#week-5)  
* [Week 6 (11-Jul – 15-Jul)](#week-6)  
* [Week 7 (18-Jul – 22-Jul)](#week-7)  
* [Week 8* (25-Jul – 29-Jul)](#week-8)  
* [Week 9* (1-Aug – 5-Aug)](#week-9)  
* [Week 10 (8-Aug – 12-Aug)](#week-10)  

\* for parts of these weeks Mike will be at an all-day everyday workshop, so will be only sporadically available.


---


### <a name="week-1"></a> Week 1 (8-Jun – 10-Jun)  

- **Tasks**
  - Read/view the [recommended materials](recommended-materials-to-review)
  - Communicate some of the differences between amplicon sequencing and metagenomics (in any format you'd like, e.g., word document/slides/whatever)
  - Go through the [essential skills page](essential-skills)
    - if they are things you're already familiar with, you of course don't need to revisit them, but for anything that is new or unfamiliar, it will help to do them 👍 

- **Deliverables**
  - Any questions or points of discussion we can chat about
  - An overview of some of the differences between amplicon sequencing and metagenomics


---


### <a name="week-2"></a> Week 2 (13-Jun – 17-Jun)  

- **Tasks**
  - Go through the tutorials on the [essential skills page](essential-skills) if not already familiar with the topics covered there
  - Make a [HackMD](https://hackmd.io/) account if you don't already have one
  - Learning things from the [HackMD Features page](https://hackmd.io/c/tutorials/%2Fs%2Ffeatures) and/or anywhere else, create a short HackMD page (about anything, the more outlandish the better) demonstrating your ability to use the markdown syntax in HackMD. Include things like:
    - having a table of contents
    - using headers
    - making a table
    - adding a codeblock with language-specific highlighting
    - putting in images
    - and anything else that catches your fancy
  - Create a [github](https://github.com/) account if you don't already have one
    - Create a new repository to be the main one for your internship this summer (name it whatever you'd like)
    - Add a README.md file that has a link to this wiki (https://github.com/AstrobioMike/GL-2022-summer-internship/wiki), and make a section for links to HackMD pages you will create during this summer (for now just adding a link to the the first one described above)
  - Review the overview figures of GeneLab's [amplicon](https://github.com/asaravia-butler/GeneLab_Data_Processing/tree/mikes-branch/Amplicon#genelab-bioinformatics-processing-pipelines-for-amplicon-sequencing-data) and [metagenomics](https://github.com/asaravia-butler/GeneLab_Data_Processing/tree/mikes-branch/Metagenomics/Illumina#genelab-bioinformatics-processing-protocol-for-illumina-metagenomics-data) processing workflows
  - Create a new HackMD page for each where you try to put into words what each "bubble"/step that is visualized is doing, and visit/get links to the programs that are listed for them
    - Feel free to work on this as a team, collaborating on the same HackMD pages, or making individual ones if wanted
    - Add the links to the HackMD pages you created to your GitHub internship repository README.md page

- **Deliverables**
  - Questions/discussion points on any of the [essential skills page](essential-skills) tutorials
  - Check/demonstrate that we have programs installed where we plan to be doing work
  - A GitHub repository for the internship with a README.md currently holding:
    - A link to this wiki
    - A link to newly the created HackMD page (about anything) demonstrating ability to use markdown there including at least the items listed above
    - Links to the newly created HackMD pages describing the major steps and providing links to the tools that are listed


---


### <a name="week-3"></a> Week 3 (20-Jun – 24-Jun)  

- **Tasks**
  - Run through this [amplicon processing tutorial](https://astrobiomike.github.io/amplicon/dada2_workflow_ex)
    - Working in the binder there will probably be easiest
    - You can stop where the "Analysis" section begins
    - This is mostly in R, but the code isn't important here, just the processing concepts are what we care about right now. So no worries if you are unfamiliar with R
    - What major step of processing from this tutorial page is not a part of GeneLab's [amplicon processing workflow](https://github.com/asaravia-butler/GeneLab_Data_Processing/tree/mikes-branch/Amplicon#genelab-bioinformatics-processing-pipelines-for-amplicon-sequencing-data)?
      - Why might this be the case? 
  - Process the test dataset through the metagenomics workflow using Snakemake on our server
    - Being familiar with Snakemake isn't necessary to use it for this, just familiarity with the command-line is needed
    - See [this page](utilizing-GeneLab's-metagenomics-workflow) for outline of how to do this
    - Put all command-line code that is used, and any changes to the configuration file, into a new HackMD page to document what you did
  - Process GeneLab metagenomics dataset [GLDS-286](https://genelab-data.ndc.nasa.gov/genelab/accession/GLDS-286/) 
    - We will need to remove human reads before processing, see [this page](removing-human-reads) for the outline for doing this
    - After doing the screen for removing human reads above, move onto processing GLDS-286
      - Follow the same process as we did for [running the workflow on the test dataset](utilizing-genelab's-metagenomics-workflow) to get, setup, and execute the workflow, but work in the location you created when performing the [human-read removal process](removing-human-reads) for GLDS-286, and be sure to point to the correct location to process the human-removed reads you generated when modifying the config.yaml file
    - Again put all code and any config file changes into a new HackMD page to document your steps

- **Deliverables**
  - Questions/discussion points about the amplicon processing tutorial
  - Questions/discussion points about the metagenomics processing
  - New HackMD pages holding any command-line commands executed while setting up or running the metagenomics processing on the test dataset and the GeneLab dataset (and add the HackMD links to your GitHub README.md)
  - The outputs of the metagenomics processing (we will probably just look at these on our server)


---


### <a name="week-4"></a> Week 4 (27-Jun – 1-Jul)  

- **Tasks**
  - We are going to start working with the validation of GeneLab-processed metagenomics data now 
    - Read through [this page](metagenomics-output-validation-testing-and-building), and run the current validation program as detailed there (on either your local computer or on the server) 
    - Look at the [current metagenomics V+V code](https://github.com/AstrobioMike/genelab-utils/blob/main/GL-validate-metagenomics) (either there or on your own computer in whatever code-editing software you prefer, if any)
      - Begin making a new HackMD page listing the main things that are being checked, including notes about how they are being checked, and codeblocks of the relevant portion of the code (as best as you can decipher)
        - If wanted, you can both collaborate on the same HackMD page if wanted, or work on individual ones, whatever works 👍 
      - Think about what each step is trying to check, how it is being done, and if we can improve them
      - In trying to figure out what things are doing, start breaking apart the primary script into your own code with just pieces of it
        - Start keeping track of any code you put together in your GitHub for the internship


- **Deliverables**
  - A new HackMD page for how the current metagenomics V+V is performed, including what is being checked, how it's being checked, codeblocks with relevant code, and any notes about how we might be able to improve what we are trying to do
  - Any of your own code in breaking things apart/figuring things out should be added to GitHub
  - Be sure to add the link to the new HackMD your GitHub README.md file


---


### <a name="week-5"></a> Week 5 (4-Jul – 8-Jul)  

We are working towards converting the earlier automated V+V programs I've made for amplicon and metagenomics to fit into a unified, organized implementation that Jonathan Oribello has been working on [here](https://github.com/J-81/dp_tools). For our part, that will start with converting the functions/checks we already have to work the way he is setting things up. Some starting information, like setting up the proper environment and accessing the demo script Jonathan put together can be found on [this page](Working-towards-Jonathan's-validation-structure).


- **Tasks**
  - For metagenomics, begin converting the check functions from Week 4's work such that they are in alignment with the system Jonathan has been building. The primary component for this will be having them return the FlagEntry-style dictionary object. 
  - For now, the test data that we have from testing the full metagenomics validation program (which we downloaded on [this section](Metagenomics-output-validation-testing-and-building#getting-mock-metagenomics-output-files-for-testing) can work for files you use when running your functions to make sure they are working as expected. 
    - But make an explicit note of what each function is checking. I will be helping to build the smallest necessary files that we can eventually include to be incorporated into test functions that validate our check functions in an automated fashion.
  - This work can be done wherever you are most comfortable, and either done all together, or separately, whatever is easiest for you
  - However the work is done, be sure to be adding the code to your GitHub repository – either as python files or notebooks or whatever is appropriate for how you are doing the work
    - Make a new directory in your internship repository that is specific to modifying/re-writing these checks
    - Create a README.md in this new directory that shows how to use/test your code and how to get test data
      - This would likely be mostly redundant with what is on [this page](Working-towards-Jonathan's-validation-structure) (involving downloading the environment yaml and installing it with conda) and what is on [this page](Metagenomics-output-validation-testing-and-building#getting-mock-metagenomics-output-files-for-testing) (with regard to downloading some test data), so feel free to just copy those parts, but then also add in how someone would get your code (like git clone, or just using `curl` on a specific url if it's all in one file, or any other way you want to explain it)
      - The idea is to explain things such that I or someone else could set up the same environment and start using your code 👍 


- **Deliverables**
  - A new directory in your internship GitHub repository that holds the above work (or links to work if it's held elsewhere), and a README.md that explains how to setup and use your code


---


### <a name="week-6"></a> Week 6 (11-Jul – 15-Jul)  

- **Tasks**
  - Continue what we were working on for Week 5 regarding metagenomics, but also do the same for amplicon now
  - Look for places where the same functions might work for both
    - Mock output data that can be used for testing can be grabbed as shown on [this page here](Amplicon-output-validation-testing-and-building#getting-mock-amplicon-output-files-for-testing)
    - Add this work to your GitHub repository also, same as above
      - Keep this work in a separate directory from the one you created to hold the metagenomics code above
      - Create a README.md in this one also that shows how to use/test your code and how to get test data, same as noted in last week above, a lot of this will be the same info already prepared (and linked above) regarding setting up the conda environment and downloading test data to use. But then also add in how someone would get your code (like git clone, or just using `curl` on a specific url if it's all in one file, or any ohter way you want to explain it)

- **Deliverables**
  - Updated code in your internship GitHub repository
  - A new directory on GitHub that holds the additional amplicon work, and a README.md that explains how to setup and use it 👍 

---


### <a name="week-7"></a> Week 7 (18-Jul – 22-Jul)  
We learned about what MAGs are from our [recommended materials](recommended-materials-to-review). The current GeneLab metagenomics processing workflow recovers MAGs if possible, and provides information about them such as quality estimates, taxonomic classification, and functional annotations. But it doesn't currently provide information about the representation of those MAGs across the samples. From the currently produced outputs, we are going to: 1) de-replicate the recovered MAGs; 2) map each samples' reads to a database of our de-replicated MAGs; 3) create a table of mean coverage for each de-replicated MAG across all samples. Weeks 7, 8, and 9 are going to be dedicated to this. More detailed example pages will be created before we get here 🙂 


- **Tasks**
  - Read about [dRep](https://drep.readthedocs.io/en/latest/), the program we'll use to de-replicate our MAG genomes
  - Install dRep (with conda)
  - Run it on a set of MAGs (either from our metagenomics processing in Week 3 or another dataset we'll choose)
  - Combine all of our MAGs into one file
  - Install (with conda) and run bowtie2 to map the reads from one sample to our combined MAG genomes
    - This will involve first making an index, and then mapping the reads (the bowtie2 documentation has an example [here](http://bowtie-bio.sourceforge.net/bowtie2/manual.shtml#getting-started-with-bowtie-2-lambda-phage-example)
  - Read about the **s**equence **a**lignment **m**ap [(sam) format](https://en.wikipedia.org/wiki/SAM_(file_format))
    - This is the output of our read-mapping, it tells us where the individual reads aligned to our reference (in this case, our MAG genomes) 
    - We will mostly be working with that in a compressed form called "bam" for **b**inary **a**lignment **m**ap
  - Install samtools (with conda) and `sort` and `index` our bam file
  - Keep track of any code you run in a new HackMD page for this, and don't forget to add the link to it to our primary GitHub repository README.md file
  

- **Deliverables**
  - A de-replicated set of MAGs
  - A sorted and indexed bam file for the one sample we did here


---


### <a name="week-8"></a> Week 8* (25-Jul – 29-Jul)  
This continues what we started figuring out in Week 7.

- **Tasks**
  - Figure out how we can pull out coverage information for all contigs from the bam file (bbmap has a program that can help us with this)
    - This value for each contig is the mean coverage of that given contig
    - For each MAG, we want to get the mean of all of its contigs' mean coverages
      - This is the mean coverage of that MAG in that sample
    - Track all commands executed in a new HackMD, and add the link to it to your internship repository primary README.md file
    - Any python scripts you can add to your repository too

- **Deliverables**
  - The mean coverage of all MAGs in the sample we are working with
  - A HackMD page detailing the code used to get the mean coverage for each MAG


---


### <a name="week-9"></a> Week 9* (1-Aug – 5-Aug)  
This week is continuing what we've started figuring out in Weeks 7 and 8. So far we figured out the code to get coverage information for each de-replicated MAG in one sample, now we are going to do it for all samples.

- **Tasks**
  - Write something that will do what we figured out above, but for all samples we tell it. 
  - Generate a table of MAG coverages across all samples of the dataset we are working with.
  - Put all your code either in a HackMD, and/or into your internship GitHub repository.

- **Deliverables**
  - A table that has the mean coverage values of each de-replicated MAG across all samples of the dataset we are working with.
  - An updated GitHub repository with the code for how this was done (with a link to the HackMD if there is one, or just the code in whatever format was used (python/unix/whatever).


---


### <a name="week-10"></a> Week 10 (8-Aug – 12-Aug)  

- **Tasks**
  - Give final GeneLab presentation (~25 minutes + 5 minutes Q&A)

- **Deliverables**
  - Final GeneLab presentation


---




