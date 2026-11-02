Welcome to this page that will guide through everything you need to know about ROSA.
But who's ROSA? It is the high-performance computing cluster of the University of Oldenburg.

The IT support have already put together a [very comprehensive wiki](https://hpcwiki.uol.de/) about its server and it is worth having a look. It contains info about its capacity, how to log into it, how to submit jobs etc, the disk quota, etc.

Then why do we need a separate wiki page? For some quality of life improvement as well as a detailed description of the specific uses that we have in the lab.

***
# Contents
- [Getting started](#getting-started)
  - [Join the working group](#Join-the-working-group)
  - [Log in to ROSA](#log-in-to-ROSA)
  - [Setting up an ssh key](#setting-up-an-ssh-key)
  - [Setting up a work environment](#Setting-up-a-work-environment)
- [Getting help](#getting-help)
  - [Nodes are down?](#nodes-are-down)
- [How to download sequencing datasets (public or private)](#How-to-download-sequencing-datasets-public-or-private)
- [Directory structure](#Directory-structure)
- [Transfer files from and to ROSA](#transfer-file-from-and-to-ROSA)
  - [Send data with Globus](#Send-data-with-Globus)
- [Working on ROSA](#Working-on-Rosa)
  - [Clusterize](#Clusterize)
- [Manage conda environments/software](#Manage-conda-environmentssoftware)
- [Using anvi'o on ROSA](#Using-anvio-on-Rosa)
  - [anvio-dev](#anvio-dev)
  - [Other versions of anvi'o](#Other-versions-of-anvio)
  - [Getting a secondary copy of anvio-dev for development](#Getting-a-secondary-copy-of-anvio-dev-for-development)
  - [Using anvi'o interactive interface](#Using-anvio-interactive-interface)
  - [Using anvi-run-workflow on Rosa](#Using-anvi-run-workflow-on-Rosa)
- [Setting up a virtual server on ROSA](#Setting-up-a-virtual-server-on-ROSA)
  - [Request the server at the UOL](#Request-the-server-at-the-UOL)


***
# Getting started
## Join the working group

You will need an university account, which should be automatically created when you join the institute. Your account ID should be 4 random letters followed by 4 random numbers like abcd1234. Funny, right?

First of all, you need to join a working group. To do that, you can log on [konto.uol.de](https://konto.uol.de) and click here:
<img width="773" alt="Screenshot 2023-01-17 at 3 31 00 PM" src="https://user-images.githubusercontent.com/10922896/214050783-687de2f1-b400-40f8-9c81-b6f40c0ec7c7.png">

Select the group `agecodatasci` and write a nice message to the IT service explaining your situation.
![Untitled](https://user-images.githubusercontent.com/10922896/214051365-470e7349-0a81-4ca1-b222-b872f706ada8.jpg)

You should be quickly added to the working group 🎉

Go to [Contents](#Contents)

## Log in to ROSA
To log on ROSA, you have to be in the university network. To do that, you can use a lan cable to one of the "university" labelled ethernet socket, use the [university's VPN](https://uol.de/itdienste/services/netzzugang) or use the eduroam network.

Note: to use the university VPN, you likely need to have 2-factor authentication set up on your university account. You can find the instructions for setting up 2FA here: [https://uol.de/2fa/einmalpasswort](https://uol.de/2fa/einmalpasswort).

Then simply open your favorite terminal and log using ssh and your university account name and password
```
ssh abcd1234@rosa.hpc.uni-oldenburg.de
```

To make your life easier, you can create/modify the file `~/.ssh/config` (on your personal computer) and add the information about Rosa like this:
```
Host rosa
  Hostname rosa.hpc.uni-oldenburg.de
  User abcd1234
  ForwardX11 yes
  ForwardX11Trusted yes
```
X11 forwarding allows you to run graphical applications on a remote server. Correspond to the ssh argument `-X` and `-Y` (trusted version).

With this config file setup, you can simply run:
```bash
ssh rosa
```

Go to [Contents](#Contents)

## Setting up an ssh key
An ssh key is an encrypted authentication system that allow you to connect to a remote server. The benefit is that you don't have to type a password anymore, but you can still setup a passphrase and the big difference with the password is that the passphrase is never sent to the remote server.

The basic principle is that your computer create a pair of keys: a private key and a public key. You can put your public key on the remote server and when you try to connect, your machine will check the compatibility between the remote public key and your private public key. If they match, no need for password. **NEVER SHARE/SEND YOUR PRIVATE KEY**.

The keys are stored in your local ssh directory `~/.ssh`. If you don't have any yet, here is how to make one:
```bash
ssh-keygen -t ed25519
```
Follow the instructions, I would suggest to use the default files name unless you know what you are doing. You can choose to set a passphrase or you can just hit return/enter to continue with no passphrase.

Note: there are multiple encryption algorithms and here I'm using ed25519. A classic one is RSA but it is not working on ROSA.

By default, you should see two new files in `~/.ssh`:
- `id_ed25519` is the private key
- `id_ed25519.pub` is the public key

You can manually copy the content of the public key and add it to the file `~/.ssh/authorized_keys` on the remote server, or use the command `ssh-copy-id`:
```bash
ssh-copy-id -i .ssh/id_ed25519.pub abcd1234@rosa.hpc.uni-oldenburg.de
```

Congratulation you can now log on Rosa without your password (or using a local passphrase) 🎉

Go to [Contents](#Contents)

## Setting up a work environment

You cannot wait to get started? Unfortunately you need to setup your environment and it can be quite a pain, especially for newcomers.

### Dotfiles

The term dotfiles refers to set of hidden files typically in your home directory (files starting with ".", use `ls -a` to see them) which are automatically run every time you log on the server (or on your computer, every time you open a new terminal tab/window). They are incredibly useful and when well-setup, they are life changing!

The main ones are `~/.bashrc` and `~/bash_profile` and there are templates that make life easier for the members of our group on ROSA. Another template file is `.condarc` in which is used to store some conda settings (list of default channels).

You can copy the lab defaults to your home directory by copy-pasting the commands below:
```bash
# save your existing dotfiles in case of total breakdown
cp ~/.bashrc ~/.bashrc-backup
cp ~/.bash_profile ~/.bash_profile-backup

# copy the group's template
cp /fs/s6k/groups/agecodatasci/ROSA_DOTFILES/.bashrc ~/
cp /fs/s6k/groups/agecodatasci/ROSA_DOTFILES/.bash_profile ~/
cp /fs/s6k/groups/agecodatasci/ROSA_DOTFILES/.condarc ~/
cp /fs/s6k/groups/agecodatasci/ROSA_DOTFILES/.clusterize_pointer ~/
```

### Useful alias present in .bashrc

A few useful aliases are present in the .bashrc that you copied in the above section. An alias is a shortcut for a command or a series of command. They are particularly useful for repetitive task, like `cd` to the group's working directory.
Here is a list of these aliases:
- `ml`, short for 'meren lab'. It is a `cd` command to the group's working directory `/fs/s6k/groups/agecodatasci`
- `anvi-activate-dev`. A shortcut for `conda activate /fs/s6k/groups/agecodatasci/VIRTUAL_ENVS/anvio-dev/`
- `q`. A multi command shortcut that show the current usage of the HIFMB nodes on ROSA, as well as the status of your current jobs.

### Personal additions to .bashrc

Please note that if you have additional shell initialization commands you wish to be run, putting them in your current `.bashrc` will prevent you from being able to copy these files over and over again when they are updated, since every time you do that you will overwrite your existing changes. To prevent that, you can create an additional file in your home directory called `~/.mybashrc`. The `.bashrc` template has the following lines in it, therefore it is setup to evaluate the contents of `~/.mybashrc` if it exists:

```
# what follows is a command to make sure you will get to import
# your own bashrc commands that will not be overwritten by copying
# merenlab specific bashrc into your home directory:
source ~/.mybashrc
```

For instance meren has the following content in his own `~/.mybashrc` file:

```
# activate anvi'o dev environment every time I login:
anvi-activate-dev

# make my terminal prompt more reasonable and less ugly:
export PS1="\[\e[0m\e[\e[1;30m\] meren (\u) @ \[\033[01;31m\]ROSA \[\033[0m\] :: \[\e[0m\e[0m \[\e[1;34m\]\]\w\[\e[m\] \[\e[1;32m\]>>>\[\e[m\] \[\e[0m\]"
```

Which initializes anvi'o dev after every login automatically, and changes the terminal prompt to this:
<img width="2048" alt="image" src="https://github.com/user-attachments/assets/e8902dd6-5d71-43a4-ad02-fb17844bfbce" />

If you don't have a `~/.mybashrc` file in your home directory, it's OK. Everything will continue working.

### Personal dotfile template

Sam put dotfiles that he uses in `/fs/s6k/groups/agecodatasci/ROSA_DOTFILES/SAM_DOTFILES` with instructions for setup and modification in `README.md`. These dotfiles provide settings for your local Mac and ROSA (where the group template is incorporated). A simple dotfile manager called [yadm](https://yadm.io/), based on git, is used for versioning and syncing machines via GitHub.

Here is what the terminal prompt looks like after loading the [lab anvi'o-dev](#anvio-dev) environment and changing to the anvi'o root directory, with the virtual environment section automatically added to the prompt upon conda activation and removed from the prompt upon deactivation, and the git section incorporated into the prompt when in a directory with a git repo:

<img width="923" height="37" alt="image" src="https://github.com/user-attachments/assets/30a37dda-012d-4ed1-8d6d-002bb061233a" />

One of the bells and whistles found in the dotfiles is a `snake` function that runs `anvi-run-workflow` with "clusterize inception" (see: [Using anvi-run-workflow on Rosa](#Using-anvi-run-workflow-on-Rosa)) by opening the command template in your editor for option adjustment and then running the command upon completion. Here, the terminal is waiting for the command to be edited (in my default editor, VS Code):

<img width="708" height="973" alt="image" src="https://github.com/user-attachments/assets/0a4c7d29-e65f-4601-9f19-bca5328d01af" />

After editing, saving the temp file, and closing the editor, the terminal asks for confirmation that you would like to run the command:

<img width="695" height="596"  alt="image" src="https://github.com/user-attachments/assets/a8158d5c-59e3-4534-8b17-48a9b4f329f5" />

Other "edit-run" commands like `snake` can easily be created using the `editrun` helper function in `.bash_utils`, emulating the `snake` function defined in that file.

Go to [Contents](#Contents)

***
# Getting help

If you need to contact the university's help-desk for technical help or questions, you can email them at <hpcsupport@uol.de>

## Nodes are down?

If one or more nodes are down (unable to run jobs, with a status like `drained`), please notify the HPC support team at <hpcsupport@uol.de> immediately so those nodes can be rebooted. From Stefan Harfst:

> Yes, please report any issues as soon as you notice them. We do check the cluster status but sometimes we might oversee something or check less regularly (e.g. during vacation time).

Go to [Contents](#Contents)

***
# How to download sequencing datasets (public or private)

You read a cool paper, and you want to play with their data from NCBI? Your collaborator sent you a collection of sequencing reads to work on? The lab just sequenced something and we need to store it somewhere? This is the section for you.

Please adhere to this workflow **as closely as possible** when storing any sequence-based dataset on ROSA.

## Why should everyone to follow this workflow?

Why? There are several important reasons:
1) Keeping the data _findable_ (without requiring your input). You will probably not be the only person in this group who uses this data. Even if that is true now, you might eventually have a successor or collaborator within the lab that needs access to it, for whatever reason. If we all stick to the organization conventions defined in this workflow (and in the [directory structure](#Directory-structure) section), then other people can find (and understand) the dataset without needing to ask you about it.
2) Keeping the data _useful_ and _usable_ with metadata and proper documentation. It's great to have data, but not knowing what the data is makes it absolutely useless. That's why every dataset should come with metadata files and documentation describing not just what it is, but what common processing steps have been done with it so far.
3) _Reproducibility_ without _repetition_. A lot of processing steps are exactly the same across many datasets: quality control, assembly, making contigs databases, and (in some cases) read mapping. We'd like to avoid the situation where everyone in the lab has to re-do this work when they want to use a dataset, so that we can save on space/time/clarity (for example, we don't want 3 different versions of the TARA assemblies spread across ROSA). But the natural outcome of this is that one day you will use a dataset that was downloaded/processed by somebody else and in that case you will need to know exactly what they did for the methods section of your paper. That means the download and processing of these datasets has to be diligently recorded for future generations.


## Key components of a well-organized and useful dataset

Every dataset that we download on ROSA needs the following:

- a consistent organization, as defined in the [directory structure](#Directory-structure) sections for PRIVATE and PUBLIC data
- a description of what the dataset contains and any associated references
  - Ideally this would be written in the README file that should be in the dataset's directory on ROSA
- detailed documentation about how the dataset was obtained and processed.
  - Ideally this would be documented on the Lab Fiesta github repository and linked within the README file on ROSA.
- METADATA!
  - People often forget to include this, and it can make the dataset effectively useless to other people in the lab (or even to you, downstream).
  - At the very least, you should include the publicly-available metadata that accompanies the samples on NCBI SRA or ENA (for public datasets). For private datasets, you should at least include the metadata created for our in-house sequencing projects or given to you by collaborators
  - If possible, you can include metadata downloaded from Supplementary Information tables of any associated references
  - Extra points if you curate some of the most important metadata (that you use in your own project to make sense of the samples) into a custom table and make it available in the dataset folder for others to use. For example, key metadata could include information about sample groups/conditions (ie controls vs treatment/disease), sampling parameters (ie sampling location, depth, or filter sizes for water samples), and any mapping between sample accession numbers and custom names.

Clearly that is a lot of stuff to include. But this workflow will walk you through the process to make sure you don't miss anything :)

## The dataset download workflow

This workflow describes the step-by-step process of creating findable/useful/reproducible datasets on ROSA. It includes the process for downloading and organizing your data in addition to common processing steps that you might additionally want to run afterwards. Hopefully it is easy to follow and has some useful advice/tips. But if not, please bring your questions/comments/suggestions to Iva.

### Step 1. Open an issue on the Lab Fiesta.

This is where you will document everything you are about to do for posterity. In the first comment of the issue, describe the dataset, who it belongs to (originally) and perhaps the reason why you are downloading it. Anything that provides context can be useful. You can copy-paste emails or messages from collaborators/sequencing centers who sent you the data. You can link any associated publications and copy-paste sections that describe the data. You can include public accession numbers, for instance for an NCBI BioProject, and/or URLs to where the data is hosted.

Give the issue a nice descriptive title, like "Downloading XXX samples from YYY". You can tag the issue with the `DATASET` and/or `data download` labels.

Here are some good examples of dataset download issues that might give you some inspiration:

- [Downloading fecal (gut) metagenomes from Su et al. 2024](https://github.com/merenlab/lab-fiesta/issues/1929)
- [Downloading and processing the TARA Pacific Coral metagenomes on ROSA](https://github.com/merenlab/lab-fiesta/issues/1914)
- [Downloading and processing the TARA Oceans datasets on ROSA](https://github.com/merenlab/lab-fiesta/issues/1883)
- [Download of genomes isolated from coral tissue (Doering et al 2023)](https://github.com/merenlab/lab-fiesta/issues/1839)
- [GTDB release 214: download and contigs.db on Carl](https://github.com/merenlab/lab-fiesta/issues/1703)

### Step 2. Create the dataset directory on ROSA

To determine where your dataset should be stored, you should follow the organization guidelines in the [directory structure](#Directory-structure) section for either PRIVATE or PUBLIC datasets, which usually involves knowing the answer to the following questions:

1) is the data publicly-available (PUBLIC) or did I get it directly from someone (PRIVATE)?
2) what kind of data does the dataset include (GENOMES, METAGENOMES, a DATABASE)? If the dataset includes multiple data types, you have a few options: make a new data type category called MIXED for mixed-type data and store the dataset under there, split the dataset's samples by type (ie, make more than one data directory), or organize the entire dataset under the majority sample type.
3) what kind of environment did this data come from (GUT, OCEAN, CORALS, LAKE_WATER, BLOOD)?

Then, create the dataset directory in the appropriate location on ROSA, giving the folder a descriptive name. For datasets coming from named projects/sampling efforts/databases, like `TARA` or `MOSAIC` or `GTDB`, you can just use that name. For datasets coming from published literature, you can use the publication citation like `NAME_et_al_YEAR` where NAME is the first author's last name and YEAR is the publication year. If neither of those apply, use your best judgment.

You should document the dataset location (and any organizational decisions, if necessary) in the Fiesta issue from Step 1.

### Step 3. Create the README

Create a `00_README.txt` file in the dataset folder on ROSA. This file should start with a ~1 sentence description of the dataset, with additional details below as needed. Please include at least the link to the associated Fiesta issue from Step 1. If there are any publications associated with the dataset, you should link those here as well.

You should add relevant details to this file as needed - anything that might be useful for someone who wants to quickly understand the dataset. Details like:

- if something is unusual/unexpected, like a missing sample or a metadata mismatch
- additional Fiesta issues for downstream processing steps (only those that are exclusively relevant to the data within this folder)

Here is an example README file from the `TARA` dataset:
```
TARA Oceans Metagenomes spanning various publications and projects.

This folder contains samples from the following ENA Projects:
PRJEB1787	prokaryotic size fraction
PRJEB9740	prokaryotic size fraction, Polar Circle
PRJEB4419	viral size fraction
PRJEB9742	viral size fraction, Polar Circle
PRJEB1788	large virus size fraction
PRJEB4352	protist size fraction

Sample SAMEA2620959 was not assembled because the assembly kept running out of memory. You can still find its QC'ed reads in the 01_QC/ folder.

Associated Fiesta Issues:
- Download, QC, and single-sample assembly/mapping workflows:	https://github.com/merenlab/lab-fiesta/issues/1883

Associated References:
- Sunagawa et al. 2020	Tara Oceans: towards global ocean ecosystems biology	https://doi.org/10.1038/s41579-020-0364-5
- Sunagawa et al. 2015	Structure and function of the global ocean microbiome	https://doi.org/10.1126/science.1261359
- Brum et al. 2015	Patterns and ecological drivers of ocean viral communities	https://doi.org/10.1126/science.1261498
- Roux et al. 2016	Ecogenomics and potential biogeochemical impacts of globally abundant ocean viruses	https://doi.org/10.1038/nature19366
- Gregory et al. 2019	Marine DNA Viral Macro- and Microdiversity from Pole to Pole	https://doi.org/10.1016/j.cell.2019.03.040
- Carradec et al. 2018	A global ocean atlas of eukaryotic genes	https://doi.org/10.1038/s41467-017-02342-1
```

### Step 4. Download the samples

How you download is very dataset specific. For PRIVATE data, you might get the samples via a file-sharing application (or email), or you might have to use `scp`/`wget` to copy the files to ROSA. For PUBLIC data, you likely have some sort of accession number and could download directly to ROSA, for instance via the [SRA download workflow in anvi'o](https://anvio.org/help/main/workflows/sra-download/).

Whatever you do, you should document it (and any associated problems) in the Fiesta issue. Here are some examples:

- [SRA download workflow example 1](https://github.com/merenlab/lab-fiesta/issues/1914#issue-2395304098)
- [SRA download workflow example 2](https://github.com/merenlab/lab-fiesta/issues/1883#issuecomment-2118211727)
- [wget example](https://github.com/merenlab/lab-fiesta/issues/1703#issuecomment-1554311942)
- [from a file-sharing application example](https://github.com/merenlab/lab-fiesta/issues/1839#issue-2220675459)

### Step 5. Organize the downloaded samples

It would be excellent if you could create and follow a similar subdirectory organization for the files as those generated automatically by our workflows. That keeps things consistent and is compatible with downstream processing of the data. Here are example subdirectories that you might need at this step:

- `01_FASTQ`: raw sequencing reads in FASTQ format
- `01_FASTA`: (meta)genome assemblies in FASTA format

Slight variations on those names are acceptable, as long as it is clear what kind of files are in the subdirectory. Other subdirectories will come later as we process the data, and all subdirectories will be roughly numbered in order of how many processing steps they have gone through (that is why the names above start with `01`).

### Step 6. Download and organize the metadata

**Every dataset directory on ROSA should include metadata for those samples.** This is because we usually need metadata to meaningfully analyze this data - for instance, to compare different sample groups or to know which samples to co-assemble.

Metadata can come from several different sources, and includes any information linked to each sample's name or accession number. Here are some examples:

- Sequencing run metadata from NCBI SRA or from ENA
- Per-sample metadata from Supplementary Tables (ie, from associated publications. Think sampling parameters like location, time, depth, filter size, etc)
- Host-related metadata for host-associated samples (like fecal/gut metagenomes. Think host attributes like age, gender, health/disease status, etc)
- Sample metadata shared via Figshare, Zenodo, or some dedicated metadata repository like [BCO-DMO](https://www.bco-dmo.org/)
- Metadata tables sent by collaborators or created by the lab

For PRIVATE data, you usually only get metadata from the last source.

For PUBLIC data, the minimum requirement is to download the sequencing run metadata, although those tables are often missing critical info like sample groups and sampling- or host-related attributes. To go beyond the minimum and get actually useful metadata, you often have to dig through Supplementary Information files or repositories that were linked from the associated publication. At worst, you might have to contact the authors.

The most important thing is that the metadata **is usable on ROSA**; ie, the files are tab-delimited (not Excel files), the sample names in the metadata table match to the sample names that you downloaded, and no samples are missing from the metadata file.

Once you have metadata, you should organize it within the dataset directory on ROSA. If it is just one file, make sure the file name is clearly labeled as metadata, like `metadata.txt`. If you have more than one file, you could create another subdirectory called `01_METADATA` and organize the files within.

Remember to describe how you got and organized the metadata in the Fiesta issue :)

If you later find yourself organizing the downloaded metadata tables into a more useful format for your analysis (ie, combining multiple tables, keeping only important columns), please feel free to include those custom tables in the dataset directory as they might be useful for others.

### Step 7. Make files that describe the paths to the samples

We will likely do at least some part of the analysis of these samples from a different directory on ROSA, like PROJECTS (or your home folder). That means it is useful to quickly access the absolute paths to the files. And since we often process samples with anvi'o snakemake workflows, might as well use the common input formats for those workflows.

For (meta)genomic or (meta)transcriptomic sequencing reads, you should make a [`samples.txt` file](https://anvio.org/help/main/artifacts/samples-txt/) with the paths to each sequence FASTQ. Paired-end reads use the typical format of `sample`, `r1`, and `r2`. Any single-reads should use a 2-column format instead (ie `sample` and `path`).

For (meta)genome assemblies, you should make a [`fasta.txt` file](https://anvio.org/help/main/artifacts/fasta-txt/) containing the path to each FASTA.

### Step 8. Common downstream processing steps

At this point, the workflow can significantly differ across datasets according to the data type and the downstream plans for the data. We like to assume that each dataset will be used more than once, and likely by more than one person, and therefore we have the opportunity to get some common processing steps out of the way. You might not have to do all of these things for the dataset you are working on. Take a look at the list, and try to guess what might be useful to have later.

A good rule of thumb (where X = some processing step) is: if you are going to do X anyway for your own project, and X doesn't involve integrating other datasets, might as well do X in the dataset directory and leave the resulting data products behind for other people to benefit from later.

Common processing steps for sequencing reads:

- Quality control. Can be done as part of the metagenomics workflow. If you do this, and you don't think you will need the raw (non-QC'ed) reads later, please delete the raw reads to save space. Results in `01_QC` subdirectory.
- Assembly. Can be done as part of the metagenomics workflow. Single-sample assemblies are a good idea here, but co-assemblies often involve some project-specific decision making and thus are better left for later. Can result in `01_FASTA` subdirectory.

Common processing steps for any sequences post-assembly:

- Making contigs databases. Can be done as part of the contigs workflow or metagenomics workflow. Results in `02_CONTIGS` or `03_CONTIGS` subdirectory. If you do this, you should make an [external genomes file](https://anvio.org/help/main/artifacts/external-genomes/) afterwards with the paths to the contigs databases.
- Functional annotation. With common databases like NCBI COGs or KEGG KOfams. Can be done as part of the contigs workflow or metagenomics workflow.
- Read mapping and profiling (of metagenomic reads against their own assemblies). Read-mapping is often project-specific, but if all you are doing is mapping a sample's reads to its assembly (no external data) it can be more generally useful, and its worth keeping the profiles in the dataset directory.

Of course, whatever processing steps you decide to run, please document it either in the existing Fiesta issue associated with the download, or (if done later) in additional Fiesta issues. Any additional Fiesta issues (and quirks of the process) should be added to the README file in the dataset directory.

You can often do these steps with snakemake workflows. If you do that, please keep the workflow config file and any other relevant files so that the steps and their parameters are reproducible/documented. You can organize them in another subdirectory called `00_WORKFLOW_FILES`, if you want.

### Step 9. Clean up unnecessary files and folders

This step is highly dependent on what was done above, but you might want to clean up the dataset directory before moving on with your life. Feel free to get rid of intermediate or temporary workflow files. You can also get rid of files that take up a lot of space _as long as you won't need them anymore_, things like raw reads if you already ran QC or SAM/BAM files from read mapping.

Here is a reference list of all subdirectories that the final, cleaned-up dataset directory might have (leading numbers may change):
- `00_WORKFLOW_FILES`: configuration and other input files for any workflows that you ran to download/process this data
- `01_FASTQ`: raw sequencing reads in FASTQ format
- `01_QC`: quality-controlled sequencing reads in FASTQ format
- `01_FASTA`: (meta)genome assemblies in FASTA format
- `01_METADATA`: files that provide per-sample or per-run metadata
- `02_CONTIGS`: contigs databases for any assemblies

#### Step 10. Setup appropriate directory and file permissions

We want to make every publicly available resources also available to other users on ROSA. You can check the current permission of the directories and files you've downloaded by using `ls -l`. The permission look something like this:

```
drwxrws--- 5 nand5072 agecodatasci 4.0K Nov  4 10:16 DIRECTORY
-rw-rw---- 5 nand5072 agecodatasci 4.0K Nov  4 10:16 file.txt
```

The first column correspond to the permission. In short, the first character is for the nature of the file (`-`) or directory (`d`). Then there are three triplets of characters `rwx` which correspond to 'read', 'write' and 'execute' permissions. The first triplet is the owner permission, the second is the working group permission and the last is for other users. Any `-` characters means that the permission is not set.
In the above case, others user have no permission at all and the file+directory are invisible to them.

We want to change these permission to 'read' only for file, and 'read' + 'execute' for directory (execute allow for `cd` in that directory). You can use chmod if you are the owner of these files/directory (otherwise, contact the owner of the file).

```bash
chmod o+rx DIRECTORY
chmod o+r file.txt
```

As you can see, following this workflow takes some extra time and effort. However, it will be very worth it in the long run because we will all save time and space.

Go to [Contents](#Contents)

***
# Directory structure

We have a standardized directory structure for our shared group directory. This allows present and future lab members to keep better track of our data, analyses, and resources.

Our file structure is divided into two part: the working space and the long-term storage space. Rosa's file system is divided into multiple components that are well described on the HPC's wiki page (https://hpcwiki.uol.de/). As a group we are using two separate file systems: 'Work' which is where you can you all your analysis and also keep raw data (private or publicly available), and 'Group' which is for long-term storage. The former benefits from very fast I/O and is perfect for analysis, the latter is only meant for long term storage and is read-only from the computing node. The second one is also backed up, making it the perfect place for storing sensitive data like freshly sequenced genomes/metagenomes/whateverisimportantforyou.

## Work
### Overview
```
/fs/s6k/groups/agecodatasci
```

```
.
├── ROSA_DOTFILES
│   └── README.md
├── COLLABORATIONS
│   ├── JulieReveillaud
│   └── TaoPan
├── LAB-FIESTA
│   ├── CODE
│   └── RESOURCE
├── PEOPLE
│   └── FlorianTrigodet
├── PROJECTS
│   └── FMT
├── RESOURCES
│   ├── PRIVATE
│   └── PUBLIC
├── SOFTWARE
│   ├── 00_README.txt
│   ├── anvio
│   ├── clusterize
│   └── EXECUTABLES
└── VIRTUAL_ENVS
    ├── anvio-7.1
    └── anvio-dev
```

The main directories are:

- LAB-FIESTA
- PROJECTS
- COLLABORATIONS
- RESOURCES
- SOFTWARE
- VIRTUAL_ENVS
- ROSA_DOTFILES
- PEOPLE

### /fs/s6k/groups/agecodatasci/LAB-FIESTA

This is simply a clone of our lab-fiesta repository (where this Wiki is located).

The purpose of this clone is to be able to access to the _issue-associated code_ we store under [the CODE directory in lab-fiesta](https://github.com/merenlab/lab-fiesta/tree/master/CODE). This way, you can use any computer to work on the code, and `pull` on ROSA to use the HPC to run the latest version of the code.

To understand under which circumstances this is useful, please consider the following scenario. Meren is working on an analysis under the following directory on ROSA:

```
/fs/s6k/groups/agecodatasci/PROJECTS/C-CoMP-BATS-LONG-READ-DATA
```

One of many tasks in this project is to conduct a deep investigation of the circular contigs in these datasets. Which is described in a lab-fiesta issue [2276](https://github.com/merenlab/lab-fiesta/issues/2276). Addressing this task requires a lot of scripts to be developed and edited, so Meren creates a directory under [CODE/2276-PROCESSING-CIRCULAR-CONTIGS](https://github.com/merenlab/lab-fiesta/tree/master/CODE/2276-PROCESSING-CIRCULAR-CONTIGS). The problem is, Meren also wants this particular directory (2276-PROCESSING-CIRCULAR-CONTIGS) to appear in the analysis directory under ROSA. For this, Meren creates a sym link for it in the following way using the LAB-FIESTA clone:

```bash
# by going into the analysis directory
cd /fs/s6k/groups/agecodatasci/PROJECTS/C-CoMP-BATS-LONG-READ-DATA/

# and then creating a sym link to CODE
ln -s /fs/s6k/groups/agecodatasci/LAB-FIESTA/CODE/2276-PROCESSING-CIRCULAR-CONTIGS \
      2276-PROCESSING-CIRCULAR-CONTIGS
```

Now Meren can use (1) a lab-fiesta issue to describe the task and its evolution, (2) use a issue-specific CODE directory to store any code that is required to be stored safely, and (3) use the LAB-FIESTA clone to create as many symlinks as necessary to make the code developing under issue-specific CODE directories linked to his analysis directory without having to create multiple clones of LAB-FIESTA.

**Extremely important note**: When you symlink your analysis directories to CODE directories under lab-fiesta, you *must* immediately create a `.gitignore` file, and make sure you will never mistakenly commit FASTA files or any other intermediate data items to the repository, ever. If you end up committing unnecessary files to lab-fiesta git, you will have very unpleasant conversations with someone senior in the lab. If you are a senior person in the lab and do this, you will be fired (Meren, read this carefully, and update that `.gitignore` file religiously).

**Another note**: For your pull/push commands on this directory to work, you will have to add a deploy key on GitHub through Lab Fiesta → Settings → Deploy keys → Add deploy key route. Ask ChatGPT how to do it. It is not necessary unless you need it (and not having many of these keys is the most secure way to go, so no worries if this makes no sense to you).

### /fs/s6k/groups/agecodatasci/PROJECTS

This is were you will be working most of the time. You can run all the commands you want and keep all relevant intermediary file for your project here.
The only thing that you should not keep in this directory is the raw data like metagenomes. These go in the [RESOURCES](##/fs/s6k/groups/agecodatasci/RESOURCES) directory.

```
└── PROJECTS
    └── FMT
        ├── 2017-Louie-Samples
        │   └── 00_README.txt
        └── 2016-w-Khan-Samples
            └── 00_README.txt
```

Within the PROJECTS directory, there are subdirectories which broadly describe the different projects going on in our lab, e.g. HAWAII-DIEL, HELGOLAND-TIME-SERIES, etc. The nature of the project will dictate what the subdirectories for each of these projects looks like.

We ask that you write a readme file for each new project directory. This file should contain a minimum of information for anyone in the lab to understand what's going on and be able to reproduce the analysis if needed.

00_README.txt _must_ contain:
- link to relevant fiesta issue, ideally a project narrative ([a nice example](https://github.com/merenlab/lab-fiesta/issues/213))

00_README.txt _may_ contain:
- path to metagenomes and/or genomes used or generated by the analysis (ie, those stored in the [RESOURCES](##/fs/s6k/groups/agecodatasci/RESOURCES) directory). But likely you will have a samples.txt or external genomes file in the project folder anyway, so this is optional.

### /fs/s6k/groups/agecodatasci/COLLABORATIONS
```
└── COLLABORATIONS
    ├── JulieReveillaud
    │   └── BlandineTrouche
    │       └── 00_README.txt
    └── TaoPan
        └── 00_README.txt
```

This is where we store the analyses performed as part of side project collaborations with other labs. For each collaboration, there should be a subdirectory with the name of the collaborating group's PI. If you are working with a particular member of the group other than the PI, you should make an additional subdirectory named after that point person. For example, if I am making a pangenome for Blandine Trouche, a member of Julie Reveillaud's lab, all my analysis files should be stored in `COLLABORATIONS/JulieReveillaud/BlandineTrouche/`. Note that names are formatted FirstnameLastname.

00_README.txt _must_ contain:
- link to relevant fiesta issue (see: [Collaborating with Other Labs](https://github.com/merenlab/lab-fiesta/wiki/Collaborating-with-Other-Labs))

00_README.txt _may_ contain:
- path to metagenomes and/or genomes used or generated by the analysis

Note that if your collaborators have an access to ROSA, you can share the path to the relevant directories and they should be able to read (not modify) the data, and therefore also copy it to wherever they want.


### /fs/s6k/groups/agecodatasci/RESOURCES
This is where we store resources generated by our lab (PRIVATE), or from publicly available sources (PUBLIC). These will mostly be **sequencing data** and their **associated metadata**.

#### PRIVATE
In this folder, we store the sequencing data produced by our lab, _or_ non-publicly available sequencing data that has been shared to us (i.e., shared by collaborators or by external people whom we have requested data from).

```
└── RESOURCES
    └── PRIVATE
        ├── GENOMES
        │   ├── CORAL_MICROBIOME
        │       └── Doering_et_al_2023              <--- An example of not-yet-public data requested from authors of a paper
        │             ├── 00_README.txt
        │             ├── 00_GENOME_METADATA.txt
        │             ├── 01_GENOMES_FASTA/
        │             ├── 02_CONTIGS/
        │             ├── external_genomes.txt
        │             └── fasta.txt
        │   └── HUMAN_GUT
        │       └── GilbertoFlores                  <--- An example of data sequenced by our collaborators
        │             ├── 00_README.txt
        │             ├── 01_GENOME/
        │             ├── 02_SHORT_READS/
        │             ├── 03_TRANSCRIPTOMICS/
        │             ├── samples_*.txt
        │             └── fasta.txt
        └── METAGENOMES
            ├── OCEAN
                └── PACBIO_DEEP_SEA_MGs_FROM_VIENNA_GROUP        <--- An example of not-yet-public data requested from MPI Cologne
                    ├── 00_README.txt
                    ├── 01_INIT_FILE/
                    ├── 02_PAIRED_END_SR/
                    ├── 03_TRIMMED/
                    ├── (...)
                    ├── ASSEMBLIES/
                    └── samples_*.txt
            └── FRESHWATER
                └── (....)
```

The PRIVATE directory is divided into the following categories based on the type of sequencing: GENOMES, METAGENOMES, TRANSCRIPTOMES, METATRANSCRIPTOMES, TRNA-SEQ. In each subdirectory, the data is sorted into broader environments like OCEAN or GUT. These directories are further broken down by projects and should each _at least_ include a 00_README.txt file, a [samples.txt](https://anvio.org/help/main/artifacts/samples-txt/) file or [external-genomes file](https://anvio.org/help/main/artifacts/external-genomes/), and a metadata file or folder (ie, `metadata.txt` or `01_METADATA`). 

If the data requires further basic processing steps that do not require integration with external data and that will produce data products commonly useful for any projects utilizing this dataset, those processing steps should be run in the dataset's folder and their documentation should be linked in the README file. Here are some examples of the processing steps that this might apply to: 
 - quality control of sequencing reads
 - assembly of metagenome samples
 - making contigs databases for genome sequences / doing basic annotation
 - (in some cases) read-mapping/profiling of read recruitment data for metagenomes against their own assemblies

We do these basic processing steps in the same dataset folder for the following reasons: 1) to ensure the basic data products are easily findable (all in one place, so people don't have to go searching through PROJECTS to find them), 2) to ensure methodology for the basic processing steps is easily traceable, and 3) to avoid multiple people repeating the same common processing steps in different projects (unless they really need to; for instance to keep methodology consistent across a multi-dataset integrative project).

Any other processing steps that are project specific or that involve different datasets (ie, read mapping from external metagenomes to assemblies) should not be done here, but rather in a folder under [PROJECTS](##/fs/s6k/groups/agecodatasci/PROJECTS).

00_README.txt _must_ contain:
- a description of what the data is, and where/who we got it from 
- link(s) to relevant fiesta issue(s) that describe the dataset, the download steps, and any further common processing steps

00_README.txt _may_ contain:
- sequencing platform(s) used
- assembly method used
- references to literature, in some cases


#### PUBLIC
In this directory, we store publicly available sequencing data and databases. Anything that can be downloaded from NCBI/ENA or other public databases goes here, especially if the dataset is large and will be broadly useful across multiple projects (so if you are just downloading one reference genome for a specific project, it doesn't necessarily have to go here and can live in the appropriate [PROJECTS](##/fs/s6k/groups/agecodatasci/PROJECTS) folder instead). In addition, public databases (that are not software-specific) such as PDB or NCBI NR can go here (software-specific databases should live in [SOFTWARE](##/fs/s6k/groups/agecodatasci/SOFTWARE) instead).

```
└── RESOURCES
    └── PUBLIC
        ├── GENOMES
        |   ├── OCEAN
        │       └── HELGOLAND_ROADS           <--- An example of a publicly-available dataset downloaded from NCBI
        │              ├── 00_README.txt
        │              ├── 01_MAGS/
        │              ├── fasta.txt
        │              └── metadata.txt
        │   └── GTDB                          <--- An example of a public database (specifically for genomes)
        │       ├── README.md
        │       └── release214/
        ├── METAGENOMES
        │   ├── OCEAN
        │       └── TARA                      <--- An example of multiple related publicly-available datasets downloaded from NCBI
        │           ├── 00_README.txt
        │           ├── 00_WORKFLOW_FILES/
        │           ├── 01_METADATA/
        │           ├── 01_QC/
        │           ├── 03_CONTIGS/
        │           ├── 05_ANVIO_PROFILE/
        │           ├── 06_MERGED/
        │           ├── samples_qc.txt
        │           └── TARA_external_genomes.txt
        │   └── GUT
        │       ├── GMrepo_min_25M_reads       <--- An example of a publicly-available dataset downloaded from NCBI
        │              ├── 00_README.txt
        │              ├── 02_FASTA/
        │              ├── samples_information.txt
        │              ├── samples.txt
        │              └── SRA_accession_list*.txt
        │       └── Su_et_al_2024            <--- An example of a publicly-available dataset downloaded from NCBI
        │              ├── 00_README.txt
        │              ├── 02_FASTA/
        │              ├── samples.txt
        │              └── PRJNA943687_SRA_Metadata.txt
        └── DATABASES
              └── NCBI_NR                     <--- An example of a public database
```

This directory is divided into subdirectories according to type of data, for instance: GENOMES, METAGENOMES, METATRANSCRIPTOMES, DATABASES. These folders are further broken down by environment or database name: GUT, OCEAN, GTDB. Finally, subfolders are created as needed per dataset, and named according to either project/cruise name (ex. TARA) or reference (ex. Su_et_al_2024). Just like for PRIVATE datasets, each (sequencing) dataset directory should contain _at least_ a 00_README.txt file, a [samples.txt](https://anvio.org/help/main/artifacts/samples-txt/) file or [external-genomes file](https://anvio.org/help/main/artifacts/external-genomes/), and a metadata file or folder (ie, `metadata.txt` or `01_METADATA`).

If the data requires further basic processing steps that do not require integration with external data and that will produce data products commonly useful for any projects utilizing this dataset, those processing steps should be run in the dataset's folder and their documentation should be linked in the README file. Here are some examples of the processing steps that this might apply to:
 - quality control of sequencing reads
 - assembly of metagenome samples
 - making contigs databases for genome sequences / doing basic annotation
 - (in some cases) read-mapping/profiling of read recruitment data for metagenomes against their own assemblies

We do these basic processing steps in the same dataset folder for the following reasons: 1) to ensure the basic data products are easily findable (all in one place, so people don't have to go searching through PROJECTS to find them), 2) to ensure methodology for the basic processing steps is easily traceable, and 3) to avoid multiple people repeating the same common processing steps in different projects (unless they really need to; for instance to keep methodology consistent across a multi-dataset integrative project).

Any other processing steps that are project specific or that involve different datasets (ie, read mapping from external metagenomes to assemblies) should not be done here, but rather in a folder under [PROJECTS](##/fs/s6k/groups/agecodatasci/PROJECTS).

00_README.txt _must_ contain:
- a description of what the data is, and where we got it from
- link(s) to relevant fiesta issue(s) that describe the dataset, the download steps, and any further common processing steps
- link(s) to references in the literature for the data

Make sure that the directory and files have the right permission for other users of ROSA: i.e. 'read' permission for files, 'read' and 'execute' for directory. To change the permission (if you are the owner of these files/directory, otherwise, contact the owner):

```bash
chmod o+rz DIRECTORY
chmod o+r file.txt
```

Then you should be able to share the path to any Rosa user and they should have read only access to these resources.

Go to [Contents](#Contents)

### /fs/s6k/groups/agecodatasci/SOFTWARE

```
└── SOFTWARE
    ├── 00_README.txt
    ├── anvio
    ├── clusterize
    └── EXECUTABLES
```

This is where you can install any software of you choice. Please create a symlink?/ of the executable files in the EXECUTABLES directory so that everyone can have it in their $PATH.

Note for the old people: if you were familiar with Midway2 (uchicago server), you could be surprised to see this directory at the root of our group's directory. It used to be placed into RESOURCES/PUBLIC. I (anonymous writer) made an executive decision. Now the RESOURCES directory contains sequencing data in both PRIVATE and PUBLIC, and we don't need an exta GITHUB directory to keep the source code of anvi'o.


### /fs/s6k/groups/agecodatasci/VIRTUAL_ENVS

Contains the conda virtual environments created by members of the lab. Feel free to create a new one there!

### /fs/s6k/groups/agecodatasci/ROSA_DOTFILES

This is where you can find three dotfiles to make your life easier on the server:
- .bashrc
- .bash_profile
- .condarc
- .clusterize_pointer

See [this relevant section](#Setting-up-a-work-environment) of the wiki to learn more about it.

### /fs/s6k/groups/agecodatasci/PEOPLE

Each lab member can create a subdirectory in the PEOPLE directory. You can work on weird or miscellaneous things in this directory, though you should generally avoid keeping stuff here.

## Group: long-term storage

The 'Group' directory is located here: `/fs/s6k/project/hifmb`. It only contains a `RESOURCES` directory that follow the same structure as the directory in `/fs/s6k/groups/agecodatasci/RESOURCES`, except it should only contains private data. Publicly available data is not considered sensitive and should be re-downloadable at any time.

***

# Transfer file from and to ROSA
This part of the wiki is about transferring data from your computer to ROSA, and vice versa.
It is useful if you acquired data and you want to use the power of ROSA, but also when you are done with your analysis and you want to share the final results with collaborator, or get them on you computer to do some fancy R figures.

Another good reason to transfer data to your computer is the lack of interactive interface for anvi'o on ROSA. The port forwarding (or something related to their firewall) from the computing node is not working at the moment. If you really need it to work, ask Florian (nicely plz) and he can help you with that or get in touch with the IT department to figure out a solution. For now, it is quite straight forward to get your contigs.db/profile.db/pan.db to your computer, or mount ROSA on your computer (see section below).

## scp
The most straight forward way to files from and to ROSA is to use `scp`. It is basically `cp` using ssh. The format is simple and I would recommend you always do it **from** your computer, regardless if you want to upload or download files:
```bash
# copy to a server:
scp /my-computer/my-file.txt abcd123@rosa.hpc.uni-oldenburg.de:/path/to/my/data/

# copy from a server:
scp abcd123@rosa.hpc.uni-oldenburg.de:/path/to/my/data/my-file.txt /my-computer/
```
If you have followed the first steps of this wiki, and have added ROSA in your `.ssh/config`, then the commands to copy from/to ROSA is as simple as that:
```bash
# copy my_genome.fasta to a project folder on ROSA
scp ~/Document/my_genome.fasta rosa:/fs/s6k/groups/agecodatasci/PROJECT/MY_NEW_COOL_IDEA/

# get a contigs.db from ROSA to my Document folder
scp rosa:/fs/s6k/groups/agecodatasci/PROJECT/MY_NEW_COOL_IDEA/contigs.db ~/Document/
```

If you have setup an [ssh key](#Setting-up-an-ssh-key), then you won't even need to type your password. Very fast, we like that.
If you have multiple files to download or upload on ROSA, I would strongly recommend that you compress them into an archive: it will take less space and be faster and you will only have to transfer ONE file (so one `scp` command).

Here is how you can compress and decompress a directory full of important files:
```bash
# compress
tar -zcvf my_archive.tar.gz /path/to/my_directory_to_compress/

# decompress
tar -zxvf my_archive.tar.gz
```

## Mount ROSA on your computer

Mounting ROSA on your laptop means that you will be able to directly access files from specific directories from your file system on your computer. Like that:

<img width="413" alt="image" src="https://github.com/user-attachments/assets/7b16e567-9c36-41f6-ab66-a270f93c7d03" />

To do that, on a Mac computer you simply have to open the file manger Finder and press `cmd + k`.
From there you can choose to mount you own work directory (different than the work directory that we share as a group):
```
smb://dss.hpc.uni-oldenburg.de/work
```
Your home directory:
```
smb://dss.hpc.uni-oldenburg.de/home
```

You can then just copy/transfer files from your computer to either your home or work directory on ROSA.
You can also use anvi'o interactive commands without downloading any database. For instance, let's say that I have a contigs.db and profile.db in my home directory on ROSA. I can mount that home directory, then `cd` into it with my terminal (for Mac):
```bash
cd /Volumes/home/
```
And start and interactive session:
```bash
anvi-interactive -c contigs.db -p profile.db
```

Shame that we cannot mount our work directory at the moment :sob:

The above command were for Mac user only. Feel free to edit that page to add more info about linux and windows user.

## Synchronize with NextCloud

Another powerful way to manage your files in and out of ROSA is to use the university cloud system. Let's imagine you finished an analysis and want to share a contigs.db with a collaborator outside of our group (no access to ROSA). You can synchronize a shared directory on the university NextCloud and a directory in your home on ROSA.

To do that, first create a directory to share on ROSA:
```bash
mkdir ~/ROSA_SHARE
```
Then log on the university cloud system: cloudstorage.uni-oldenburg.de

Go to setting (click on your profile icon, top right corner), and select the "external storage" panel.
From there, you can enter the following info. Note the entry on the right that says "ROSA_SHARE": this should match your folder in your home directory on ROSA.

<img width="1422" alt="image" src="https://github.com/user-attachments/assets/62cc245d-2fa8-47b2-9f3c-8100aea3ba93" />

If everything worked so far, you are golden. You can now copy the final your final contig.db to your shared folder and create a link from NextCloud to share it with your collaborator:
```bash
cp /fs/s6k/groups/agecodatasci/PROJECT/MY_NEW_COOL_IDEA/contigs.db ~/ROSA_SHARE
```
<img width="1422" alt="image" src="https://github.com/user-attachments/assets/600ef39e-5691-4047-9b53-23c94dc2cf96" />

We also have a directory to share files directly from our group directory. Everyone can also mount this location to their nextcloud to generate/manage download links. The idea is the same as above, the only think that changes it the "Share" which is "groups", and the remote folder which is "agecodatasci/ROSA_SHARE_NEXTCLOUD":

<img width="911" height="380" alt="image" src="https://github.com/user-attachments/assets/06a375b2-7a19-4c6b-8cb8-7ffc3d7d67d3" />

Don't forget to enable sharing:
<img width="911" height="453" alt="image" src="https://github.com/user-attachments/assets/8daaae5e-6809-4066-b2a7-f240fe5b6742" />

Now navigate back to your main next cloud page to the External storage tab on the left. From any of the shared directories, you can create links to share with collaborators. For this they seem to need to be files (from Katy please correct me if I am wrong!) and you click on the plus person icon on the right of the folder to generate an external share for a public link. 

However, these links only lead to a webpage where a user can start a download. You cannot directly download using `curl` or `wget` with the link itself, but there is a workaround here.
Your link should look like this: `https://cloud.uol.de/s/XXXXXXXX`, where the `XXXXXXXX` (note the number of X here isn't always the correct number of characters for external public links) is the unique identifier.
To make it downloadable link, copy paste the unique ID into this URL: `https://cloud.uol.de/public.php/dav/files/XXXXXXXX`
Then you can use `curl` and co.:

```bash
curl -L https://cloud.uol.de/public.php/dav/files/XXXXXXXX -o file.whatever
```

## Send data with Globus

Some institutes ask you to send (large) datasets with [Globus](https://www.globus.org/). Globus moves data between "endpoints". The other institute usually has a proper one, but the UOL does not: our university shows up in the Globus login list, but logging in with it fails. The workaround is to log in to Globus with your personal account (e.g. your ORCID) and turn ROSA into your own personal endpoint with Globus Connect Personal (GCP).

The overall plan:
1. Setup a personal endpoint on ROSA (only once).
2. Tell GCP which directories Globus is allowed to see.
3. Start the endpoint on a computing node with `clusterize` and keep it running during the transfer.
4. Start and monitor the transfer from the Globus website.

### Step 1. Setup your personal endpoint

This step is interactive, so do it directly on the login node (it is very light):
```bash
module load GlobusConnectPersonal/3.2.7
globusconnectpersonal -setup
```
Since there is no graphical interface, GCP gives you a URL to open in the browser of your computer. Log in to Globus (e.g. with ORCID), copy the code you get back into your terminal, and give a name to your endpoint (for instance `rosa-abcd1234`).

The configuration is stored in `~/.globusonline/lta/`. Since your home directory is accessible from all the nodes, the endpoint can then be started from any computing node.

### Step 2. Choose which directories Globus can access

By default, Globus can only see your home directory. You can change that by editing the file `~/.globusonline/lta/config-paths`. Each line is `<path>,<sharing flag>,<read/write flag>`, so to add a project directory in read-only mode (all you need to send data):
```
~/,0,1
/fs/s6k/groups/agecodatasci/PROJECTS/MY_NEW_COOL_IDEA/,0,0
```

If you edit this file while the endpoint is running, you need to restart it (see below).

If you only want to send part of a directory (some files or sub-directories should not be sent), the easiest is to make a copy of that directory with hard links, then remove what you don't want from that copy:
```bash
cp -al MY_DATA MY_DATA_TO_SEND
rm -r MY_DATA_TO_SEND/subdir/do_not_send
```
`cp -al` does not duplicate the data: it is instantaneous and takes virtually no space. Removing files from the copy does not affect the original. But do **not** modify files in the copy, as they are the same files as the original. Don't use symlinks for this, Globus does not play well with them. Remove the copy once the transfer is done.

### Step 3. Start the endpoint with clusterize

The endpoint must be running during the whole transfer, so we send it to a computing node (they all have internet access) instead of running it on the login node:
```bash
clusterize "module load GlobusConnectPersonal/3.2.7 && globusconnectpersonal -start" -n 1 -t 2-00:00:00 -o globus_endpoint
```
`globusconnectpersonal -start` runs until the job is killed, so adjust the time limit `-t` to the size of your transfer. If the job stops before the transfer is complete, Globus will pause the transfer and resume it once you start the endpoint again. Only run one endpoint at a time.

If your endpoint does not show up as connected, add `-debug` to the start command and check the job's log files.

### Step 4. Transfer your data from the website

Log in to [app.globus.org](https://app.globus.org) with the same account you used in Step 1 and go to the "File Manager":
- on one side, search for your endpoint (`rosa-abcd1234`) and navigate to the data you want to send,
- on the other side, search for the collection of the other institute and navigate to the destination directory,
- select what you want to send and click "Start".

You can follow the progress in the "Activity" tab, and you will get an email when the transfer is done. You can then kill the clusterize job to stop the endpoint (`scancel <job_id>`).

A few things to keep in mind:
* The other institute needs to give your Globus identity (the one you logged in with) access to their collection, with write permission. Ask them before you start.
* The destination should be an institutional endpoint. Transfers between two personal endpoints require a paid Globus subscription.
* Globus is slow with many small files. If that's your case, consider compressing them into an archive first (see [scp](#scp)).

Go to [Contents](#Contents)



***
# Working on Rosa
Rosa uses the SLURM scheduler to allocate resources among its various users. There are two kinds of resource requests for your computational jobs: interactive sessions and non-interactive (aka batch) jobs. An interactive session means that you want to log in to a node in our partition, run your commands, and see the output on your terminal (a possible use-case for this is running `anvi-interactive`).

The HPC's wiki contains a [lot of information on how to use SLURM on Rosa](https://hpcwiki.uol.de/hpc-usage/the-basics/submitting-jobs-with-slurm).

Instead of discussing the ways of SLURM, let's talk about THE ACTUAL tool that you are going to use all the time, namely `clusterize`.

Go to [Contents](#Contents)

## Clusterize
You don't know about SLURM, and you don't want to know about it? I understand. Take a seat.
[Clusterize](https://github.com/ekiefl/clusterize) is a SLURM wrapper written by Evan Kiefl and it makes life easier.

### The basics

It is as easy as taking your command that you want to submit:

```
<your-command>
```

And converting it to

```
clusterize "<your-command>" -n 3 -j my_job
```

It's very important that your command is enclosed with double quotes, otherwise you'll run into trouble. If your command itself contains double quotes, each of them must be proceeded with a `\`. For example, `clusterize "echo \"$HOME\""`.

Go to [Contents](#Contents)

### Setting up clusterize

If you want to use clusterize in your own environment, you can run the following command:
```bash
cd /fs/s6k/groups/agecodatasci/SOFTWARE/clusterize
python setup.py install --user
```

To test if it worked, `cd` out of the directory (essential) and type `clusterize --help`:

```
cd ..
clusterize --help
```

Go to [Contents](#Contents)

### Customize clusterize

There are a bunch of other parameters that we want to be set by default, like the partition.
To get the default configuration, you can follow the instructions in [Dotfiles](###Dotfiles).


The first time you run clusterize, it creates the files:
```
~/.clusterize_pointer
~/.clusterize_history
~/.clusterize_config
```

If you know what your are doing, you can modify these files.

Now your clusterize command is ready for use!

Go to [Contents](#Contents)

### Useful Parameters

Learn more about what `clusterize` can do for you. Get a brief overview at https://github.com/ekiefl/clusterize or better yet, learn from the command line:

```
clusterize -h
```

Go to [Contents](#Contents)

### Submitting Many Jobs

If you want to submit many jobs, you could do something like this:

```
ls | while read file; do
    clusterize -n 1 "anvi-gen-contigs-database -f $file -o $file.db"
done
```

In other words, create a bash loop where you `clusterize` what is looped through.

There is a group job limit, this is called the "MaxJobsPerAccount" listed as the reason for queued jobs. We have a maximum job allowance of 250 jobs, so if you _really_ want to submit a lot of jobs please consider using an array to allow other members of the group to still use ROSA. 

Go to [Contents](#Contents)

### Submit jobs to the large memory node

In addition to the 14 'standard' nodes, we have access to a large memory node with 4Tb of memory. By default, `clusterize` is configured to use the standard nodes, but you can ask for the large memory one by specifying the partition `mpcp_hifmb.p`:

```
clusterize -n 1 -p mpcp_hifmb.p "myFavoriteAssembler ..."
```

Note that you can provide multiple partition's name and if you want your job to run on either the standard and the large memory node, you can do that:

```
clusterize -n 1 -p mpcp_hifmb.p,mpcs_hifmb.p "whynot"
```

Do you always forget the partition name for the large memory node? Me too. You can always use the command `q`, which shows the status of all HIFMB nodes, and you'll find the name of the partition in the first line corresponding to the large memory node.

Go to [Contents](#Contents)

### Clusterize for python < 3.10

Clusterize uses a python package called colored that is not compatible for python version 3.10 without some changes in the code.
We have a solution for that, and it is called `clusterize-legacy`. It should already be in your path as it is located in `/fs/s6k/groups/agecodatasci/SOFTWARE/EXECUTABLES`.

When you first create a conda environment that uses python <3.10, you will have to instal `colored` once using the following command:

```bash
pip install colored
```
Then you are all good and you can use `clusterize-legacy` in the same way as `clusterize`.

Go to [Contents](#Contents)

***
# Manage conda environments/software

_Warning: this section is about loading and installing non-anvi'o software tools on Rosa. If you are working with anvi'o or its dependencies, you should load our anvi'o environment._

Software installed on Rosa by the IT service is organized into environment modules. You need to load an environment in order to access the software you want. To check what software modules are available, run
```
module avail
```
and it will give you a big list. You can search in that list for the software you want.

For example, if you want to run a blast analysis, you would find the module `blastplus`. You could then activate the relevant module by doing something like
```
module load BLAST+
```

Alternatively, we can install software using conda. To see the available conda environments, you can use `conda env list` and activate the environment you want with
```
conda activate ENVIRONMENT
```
where ENVIRONMENT is replaced by the name of the environment.

We have some of our own installed environments in the `/fs/s6k/groups/agecodatasci/VIRTUAL_ENVS/` directory, including one for anvi'o.

Go to [Contents](#Contents)

### Installing software with conda
If the software you want is missing, you can either email the IT service to install it for you, or create an environment and install it yourself using Conda (probably the preferred option). To do it yourself, first create a conda environment (replacing `<ENVIRONMENT>` with the name you want for the environment):
```
conda create -p /fs/s6k/groups/agecodatasci/VIRTUAL_ENVS/<ENVIRONMENT>
```

Then, activate the environment with `conda activate /fs/s6k/groups/agecodatasci/VIRTUAL_ENVS/<ENVIRONMENT>`, and then proceed to install your desired software using `conda install <PACKAGE>`while it is active.

Go to [Contents](#Contents)

### Installing software outside of conda
Not all software tools have a convenient `conda` option. For example, sometimes you may need to download binaries from the internet, or clone github repositories. To do this:
 - Download the software to the `/fs/s6k/groups/agecodatasci/SOFTWARE` folder

 - If you must install other packages or libraries for the software to work, we suggest you to make a conda environment for this software using `conda create -p /fs/s6k/groups/agecodatasci/VIRTUAL_ENVS/<SOFTWARE-NAME>` and activating it before you install them.

 - Symlink any executable files to our `EXECUTABLES` folder so that the software can be accessed by anyone in the lab (as this location is in the `$PATH` variable in `/fs/s6k/groups/agecodatasci/ROSA_DOTFILES/.bashrc`):
 ```
 cd /fs/s6k/groups/agecodatasci/SOFTWARE/EXECUTABLES
 ln -s ../<SOFTWARE-DIRECTORY>/<EXECUTABLE> .
 ```

 - Or if you are using a conda environment, you can add the executable files to the path with this command:
```
conda env config vars set PATH=/fs/s6k/groups/agecodatasci/SOFTWARE/your_software/bin/:$PATH
```

Go to [Contents](#Contents)

# Using anvi'o on Rosa

So now you are an expert on Rosa, and you want to do some real analysis using our favorite software, anvi'o.

## anvio-dev
We recommend using the development version of anvi'o, which is in a virtual environment called `anvio-dev`. The `/fs/s6k/groups/agecodatasci/ROSA_DOTFILES/.bashrc` file has an alias to load this environment.
```
anvi-activate-dev
```

If you want this functionality, you can run `cp /fs/s6k/groups/agecodatasci/ROSA_DOTFILES/.bashrc ~/.bashrc`.

Otherwise, to activate this environment yourself, you can run the following:
```
conda activate /fs/s6k/groups/agecodatasci/VIRTUAL_ENVS/anvio-dev
```

Go to [Contents](#Contents)

## Other versions of anvi'o

We have a stable installation of anvi'o v8 There is also an alias present in the shared `.bashrc`:
```
anvi-activate-8
```

Or you can manually load the environment:
```
conda activate /fs/s6k/groups/agecodatasci/VIRTUAL_ENVS/anvio-8
```

## Getting a secondary copy of anvio-dev for development

If you are actively developing your own branch of anvi'o, you may want a version of anvi'o that you can set to this branch for testing/development on Rosa. To get this secondary copy, it is easiest to clone the existing anvio-dev into your own directory:
```
conda create -p /fs/s6k/groups/agecodatasci/PEOPLE/$USER/anvio-$USER --clone /fs/s6k/groups/agecodatasci/VIRTUAL_ENVS/anvio-dev
```

Then, you'll need to git clone the latest anvio and :

```
mkdir -p /fs/s6k/groups/agecodatasci/PEOPLE/$USER/github && cd /fs/s6k/groups/agecodatasci/PEOPLE/$USER/github/
git clone --recursive https://github.com/merenlab/anvio.git

# BE SURE TO CHANGE THE PATHS IN THE ACTIVATION SCRIPT
cat <<EOF >${CONDA_PREFIX}/etc/conda/activate.d/anvio.sh
# creating an activation script for the the anvi'o dev conda environmnet
# so (1) Python knows where to find anvi'o libraries, (2) BASH knows
# where to find its programs, and (3) every time the environment is activated
# it downloads the latest code from the master repository
export PYTHONPATH=\$PYTHONPATH:/fs/s6k/groups/agecodatasci/PEOPLE/[YOUR_USERNAME]/github/anvio/
export PATH=\$PATH:/fs/s6k/groups/agecodatasci/PEOPLE/$USER/github/anvio/bin:/fs/s6k/groups/agecodatasci/PEOPLE/$USER/github/anvio/sandbox
echo -e "\033[1;34mUpdating from the master repository in GitHub \033[0;31m(press CTRL+C to cancel)\033[0m ..."
cd /fs/s6k/groups/agecodatasci/PEOPLE/$USER/github/anvio/ && git pull && cd -
EOF
```

Option 2 if `conda --clone` isn't doing the trick:

Follow the online anvio installation tutorial using the section "Show/hide A more conventional way to generate the conda environment" except change the location of the conda env and anvi'o repo to fit Rosa conventions i.e. follow the tutorial exactly but replace following commands with your appropriate username etc. :

```
# Put the conda env in your own directory
$ conda deactivate
$ conda create -y -p /fs/s6k/groups/agecodatasci/PEOPLE/$USER/conda-envs/anvio-$USER python=3.10
$ conda activate /fs/s6k/groups/agecodatasci/PEOPLE/$USER/conda-envs/anvio-$USER

# Same with the anvi'o repo
mkdir -p /fs/s6k/groups/agecodatasci/PEOPLE/$USER/github && cd /fs/s6k/groups/agecodatasci/PEOPLE/$USER/github/
git clone --recursive https://github.com/merenlab/anvio.git

# BE SURE TO CHANGE THE PATHS IN THE ACTIVATION SCRIPT
cat <<EOF >${CONDA_PREFIX}/etc/conda/activate.d/anvio.sh
# creating an activation script for the the anvi'o dev conda environmnet
# so (1) Python knows where to find anvi'o libraries, (2) BASH knows
# where to find its programs, and (3) every time the environment is activated
# it downloads the latest code from the master repository
export PYTHONPATH=\$PYTHONPATH:/fs/s6k/groups/agecodatasci/PEOPLE/$USER/github/anvio/
export PATH=\$PATH:/fs/s6k/groups/agecodatasci/PEOPLE/$USER/github/anvio/bin:/fs/s6k/groups/agecodatasci/PEOPLE/$USER/github/anvio/sandbox
echo -e "\033[1;34mUpdating from the master repository in GitHub \033[0;31m(press CTRL+C to cancel)\033[0m ..."
cd /fs/s6k/groups/agecodatasci/PEOPLE/$USER/github/anvio/ && git pull && cd -
EOF
```

Both commands will take a long time to run. But after it is done, you can activate the resulting environment, checkout your development branch in the new copy of anvi'o, and then test whatever hard-core updates you've been making to the codebase.

Go to [Contents](#Contents)

## Using anvi'o interactive interface

Your data is ready and you cannot wait to visualize it! One option could be to download the final database and run the interactive interface of anvi'o locally, but sometimes these databases are too big. So you want to run a command like `anvi-interactive` on ROSA.
Unfortunately we cannot use `clusterize`, instead we have to start an interactive job using `sinteractive`.

This section of the wiki is divided into multiple parts:
 - Setup port forwarding
 - Setup your local computer
 - A port for each one of us
 - Use sinteractive
 - Run anvi-interactive and similar commands

### Setup port forwarding

First of all, you will have to set up your port forwarding. As of 2025, Florian thinks of ports are little doors, privilege accesses, between your computer and the server. Through this door, ROSA will be able to discuss with your browser and you will be able to access the interactive interface. Is that an accurate description of ports? Maybe. What you need to remember is that (1) a  port number can only be used by one session (a tab in your terminal) at a time. If it is already used, it is already used. And (2) you need to specify the port when you use ssh to access ROSA.

For this example, we will use the port 8080. Note that we have established a port number distribution to ensure each lab member have a unique port to use. If none are available, pick a number above 1024. If it does not work, you will likely see a message error. Don't worry, you are probably not breaking anything.

Here is an example of shh command with port forwarding:

```
ssh -L 8080:localhost:8080 rosa
```

Simple, but spare yourself the trouble of typing this long command every time and create an alias in your `.bashrc` on your local machine. If google is not working for you today, please harass Florian to know more about bash aliases.

### Setup your local computer

This step is optional but it will make your life easier: the anvi'o interactive interface will automatically open in your browser, no need to copy and paste a url. It is all based on [this tutorial about how to use anvi'o on a remote server](https://merenlab.org/2018/03/07/working-with-remote-interative/#the-local-creating-an-alias).

First you will need to create a file in the `~/.ssh` directory.
```
~/.ssh/run_webbrowser.py
```

In this file, copy and paste the following code:

```
import sys
import webbrowser

for line in sys.stdin:
    if "OPEN_ON_LOCAL[" in line:
        line = line.replace("0.0.0.0", "127.0.0.1")
        webbrowser.open(line.split("OPEN_ON_LOCAL[")[1].split("]")[0])
```

For this quality-of-life-trick to work, you need to ssh to ROSA with a very long (too long) command. So you HAVE to use bash alias. You can write the following line into your `.bashrc` (replace the port number by yours):
```
alias rosa="ssh -L 8080:localhost:8080 rosa | tee /dev/tty | python3 ~/.ssh/run_webbrowser.py"
```


### A port for each one of us

You can find the port attribution here on ROSA: `/fs/s6k/groups/agecodatasci/SOFTWARE/SHARED/port_allocation`

Here is the file at the time of writing this sentence:
```
[[ "$(whoami)" = "tepp5511" ]] && export ANVIO_PORT=8080  # Meren
[[ "$(whoami)" = "elgo4396" ]] && export ANVIO_PORT=8577  # Iva
[[ "$(whoami)" = "patz5242" ]] && export ANVIO_PORT=8180  # Florian
[[ "$(whoami)" = "bube0466" ]] && export ANVIO_PORT=8100  # Mete
[[ "$(whoami)" = "gegu0440" ]] && export ANVIO_PORT=8110  # Xixi
[[ "$(whoami)" = "larm6177" ]] && export ANVIO_PORT=8120  # Sarah
[[ "$(whoami)" = "tele0144" ]] && export ANVIO_PORT=8130  # Alex
[[ "$(whoami)" = "xuaf2725" ]] && export ANVIO_PORT=8140  # Katy
[[ "$(whoami)" = "sore6591" ]] && export ANVIO_PORT=8150  # Avril
[[ "$(whoami)" = "jert0988" ]] && export ANVIO_PORT=8160  # Amy
[[ "$(whoami)" = "zina4710" ]] && export ANVIO_PORT=8170  # Jessika
[[ "$(whoami)" = "mueb6691" ]] && export ANVIO_PORT=8090  # Matthias
[[ "$(whoami)" = "gebi9651" ]] && export ANVIO_PORT=8190  # Sam
```

If you are new to the group, or don't like the random number that was attributed to you, fell free to modify the file but make sure each port numbers are unique. If you want to know what is the port attributed to your username, to use the above table but rather check directly in the `port_allocation` file on ROSA.


### Use sinteractive

Slurm does not have a command to start interactive jobs by default (srun can do something similar but it won't work for application like `anvi-interactive`). The solution is a program called `sinteractive` that basically starts a job on the cluster, then ssh into the node where the job is running and start a detachable screen session. I modified the program so that it accepts a new parameter: a port number! Better yet, it will automatically look for the `$ANVIO_PORT` variable (setup in the above section) and use it to ensure that you can then use anvi'o interactive interface.

The basic usage of the command for an interactive job using one core, 15Gb of memory, on an HIFMB node:
```
sinteractive -p mpcs_hifmb.p -n 1 --mem=15G
```

And because we like bash alias, your `.bashrc` on ROSA should already contain an alias for the above command called `si`. Yes, that's the name of the alias. Simply type `si` and you will start a simple interactive job on ROSA.


### Run anvi-interactive and similar commands

Once you started an interactive job on ROSA, you will need to activate your anvi'o environment. Then you should be able to use `anvi-interactive`, `anvi-display-pan` and any other interactive interface the same way you normally do on your machine (if you followed all the above steps and are using your attributed port):
```
anvi-interactive -c CONTIGS.db -p PROFILE.db
```

If by any chance you are a different port number (you still have to use one) and have not setup the webbrowser.py, then you would need to add a couple or arguments to the anvi'o command:
```
anvi-interactive -c CONTIGS.db -p PROFILE.db --server-only -P 8080
```


## Using `anvi-run-workflow` on Rosa

Suppose you wanted to run an anvi'o pangenomics workflow on Rosa. You have the requisite `config.json`, `fasta.txt`, etc. ready in your directory. You now enter a screen (using the `screen` command. If you are not familiar with it, then you can refer to [this page](http://merenlab.org/2018/07/09/anvio-snakemake-workflows/#default-mode) and search for the section about `screen`).

Now when you run `anvi-run-workflow` inside the `screen`, all you need to do is specify how to submit each job to the cluster (this is similar to what is explained [here](http://merenlab.org/2018/07/09/anvio-snakemake-workflows/#what-to-do-when-submitting-jobs-with-a-slurm-system))

```
anvi-run-workflow -w <workflow_name> \
                  -c config.json \
                  --additional-params \
                    --cluster \
                        "clusterize \
                            -j={rule} \
                            -o={log} \
                            -c={threads} \
                            -x" \
                        --jobs <max_number_of_jobs_in_parallel> \
                        --resources nodes=<max_total_threads_across_all_jobs> \
                        --latency-wait 100
```

A few notes about the parameters in the command above:

* The inner `clusterize` (the one inside `--cluster`) is the command snakemake uses to submit *each individual rule* as its own SLURM job. There, `-c={threads}` requests `--cpus-per-task` equal to the number of threads that rule needs (this is the correct parameter for a multi-threaded program; do **not** use `-n`, which sets the number of *tasks*, not the number of cores per task). `-o={log}` sends the job's log to the rule's log file, and `-x` keeps the job/log names predictable by not appending a random string.

**`--jobs` and `--resources nodes=` are two different knobs, and it is important not to confuse them:**

* `--jobs` is the **maximum number of jobs snakemake will have in the SLURM queue at the same time**. It is a *count of jobs*, not a count of CPUs. If three jobs each request 10 threads, then `--jobs 3` lets all three run at once — that is 30 CPUs in use, not 3.
* `--resources nodes=` is the **total number of threads (CPUs) that all running jobs may use at once**. Every anvi'o rule declares a `nodes` resource equal to its `threads` value, so snakemake will only start a new job as long as the sum of threads across all running jobs stays within this budget. **This is the knob that actually limits your total CPU footprint on the cluster**, and it should normally be set to the `max_threads` value from your config file (i.e. the total number of threads you want the whole workflow to use).

A good mental model: `--resources nodes=` is your total CPU budget, and `--jobs` is a safety cap on how many separate jobs can be queued at once. It is perfectly fine to set `--jobs` to the same value as `nodes=` (a safe ceiling, since each job uses at least one thread), or to set it lower if you specifically want to limit the number of concurrent submissions regardless of their size.

If you have a workflow that will run longer than a few days or is processing over 100 items, consider using `clusterize` to launch the snakemake workflow itself (aka `clusterize inception`, `nested clusterized`, or `double clusterize`!). `Screen` and `tmux` can become unreliable over long periods and are also memory constrained. By sending the _run workflow as a job itself_, the workflow will continue to send jobs to the slurm scheduler and have the flexibility to adjust its memory. 

Here, the best strategy is to create a script (such as `00_RUN.sh`) in your work directory to have your fancy command to run your clusterize inception. If you have the latest `.bashrc` file in your home directory (if you don't you can always update it using `cp /fs/s6k/groups/agecodatasci/ROSA_DOTFILES/.bashrc ~/`), you should be able to run the following command in your terminal,

```
snake > 00_RUN.sh
```

which should populate your newly generated `00_RUN.sh` file with the following content:

```
clusterize "anvi-run-workflow -w <WORKFLOW_NAME> \
                  -c <CONFIG_JSON> \
                  --additional-params \
                    --cluster \
                        \"clusterize \
                            -j={rule} \
                            -o={log} \
                            -c={threads} \
                            -x\" \
                        --jobs <MAX_JOBS_IN_PARALLEL> \
                        --resources nodes=<MAX_TOTAL_THREADS> \
                        --latency-wait 100" \
           --job-name <JOBNAME> \
           --dont-add-random-string-to-job-name-and-outputs \
           --mail-user <USERNAME@@uni-oldenburg.de> \
           --mail-type ALL
```

After editing the necessary variables, such as

* `<WORKFLOW_NAME>` for your anvi'o workflow,
* `<CONFIG_JSON>` for your config file,
* `<MAX_JOBS_IN_PARALLEL>` for the maximum number of jobs you want submitted to the queue at once (see the explanation of `--jobs` vs `--resources nodes=` above),
* `<MAX_TOTAL_THREADS>` for the total number of threads (CPUs) all running jobs may use at once (usually the `max_threads` value from your config file),
* `<JOBNAME>` to give a meaningful name for your job,
* and `<USERNAME@uni-oldenburg.de>` to receive emails from the server about the progress of your jobs (which has to end with `@uni-oldenburg.de` otherwise you will not get any emails),

You can simply run,

```
bash 00_RUN.sh
```

And follow the progress of your job by taking a look at the log file it generates soon after:

```
tail -f <JOBNAME>.log
```

You can press `CTRL-C` anytime and move on with your day. Your jobs and the job that runs your jobs will be moving on happily (until they don't (in which case you will hopefully get an email)).

### Workflows with GPU jobs

Some workflow rules need a GPU, for instance the structure prediction rules that run ColabFold (`colabfold_predict`, or `anvi_gen_structure_database` when its `--engine` is `colabfold`). These rules declare how many GPUs they need through the snakemake resource `gpu`, and you can pass that number to `clusterize` with its `-g` flag, which books the GPUs for the job (`-g=0` means no GPU).

Only the rules that need a GPU declare a `gpu` resource, so you also need to give every other rule a default value of 0 with `--default-resources gpu=0`. Without it, snakemake cannot fill in `-g={resources.gpu}` for these rules and stops before submitting any job.

GPU jobs should also go to the GPU partition, and only GPU jobs. You can do that with a custom `partition` resource: `--default-resources` sets the standard partition for every rule, and `--set-resources` sets the GPU partition for the rules that need a GPU. `clusterize` then receives it with `-p={resources.partition}`:

```
clusterize "anvi-run-workflow -w <WORKFLOW_NAME> \
                  -c <CONFIG_JSON> \
                  --additional-params \
                    --cluster \
                        \"clusterize \
                            -j={rule} \
                            -o={log} \
                            -c={threads} \
                            -g={resources.gpu} \
                            -p={resources.partition} \
                            -x\" \
                        --default-resources gpu=0 partition=mpcs_hifmb.p \
                        --set-resources colabfold_predict:partition=mpcg.p \
                        --jobs <MAX_JOBS_IN_PARALLEL> \
                        --resources nodes=<MAX_TOTAL_THREADS> gpu=<MAX_TOTAL_GPUS> \
                        --latency-wait 100" \
           --job-name <JOBNAME> \
           --dont-add-random-string-to-job-name-and-outputs \
           --mail-user <USERNAME@uni-oldenburg.de> \
           --mail-type ALL
```

A few things to keep in mind:

* List under `--set-resources` only the rules that actually use a GPU in your config. For structure prediction, that is `colabfold_predict` when `split_msa_and_predict` is `true`, or `anvi_gen_structure_database` when ColabFold runs in a single step (`--set-resources anvi_gen_structure_database:partition=mpcg.p`). With MODELLER, `anvi_gen_structure_database` does not need a GPU and should stay on the standard partition.
* Write `--resources` in full, not `--resource`. Snakemake accepts both, but anvi'o only recognizes the full spelling, and otherwise adds its own `--resources nodes=...`, which silently replaces your value.
* `gpu=<MAX_TOTAL_GPUS>` in `--resources` works like `nodes=`, but for GPUs: it is the total number of GPUs that all running jobs may book at once. Since each GPU job books one GPU by default, it is also the maximum number of GPU jobs in the queue at the same time. Please keep it reasonable, the GPU partition is shared with everyone.

Go to [Contents](#Contents)

# Setting up a virtual server on ROSA

## Request the server at the UOL

It can be requested on the Serviceportal website https://servicedesk.uni-oldenburg.de/tas/public/ssp/

After login the request form can be found by:
<img width="975" height="575" alt="image" src="https://github.com/user-attachments/assets/eb7324bc-0f67-4019-8c08-a220f7cc1248" />

<img width="979" height="853" alt="image" src="https://github.com/user-attachments/assets/9ee89bf1-cf8d-4a6a-ae5a-9fca54bad1f4" />

<img width="971" height="756" alt="image" src="https://github.com/user-attachments/assets/4ae8e863-e0be-496f-8f47-1f60c2bba8f4" />

For a development server check these options:

<img width="975" height="856" alt="image" src="https://github.com/user-attachments/assets/a917d39c-3c1f-464a-be4e-740e8a09594c" />

---

Go to [Contents](#Contents)