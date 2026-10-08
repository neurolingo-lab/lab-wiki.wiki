- [The Unige Clusters: Baobab, Yggdrasil, and Bamboo](#the-unige-clusters-baobab-yggdrasil-and-bamboo)
  - [Why bother with the cluster?](#why-bother-with-the-cluster)
  - [How clusters work](#how-clusters-work)
    - [The login node](#the-login-node)
    - [The scheduler](#the-scheduler)
    - [Partitions](#partitions)
    - [Storage](#storage)
    - [Bringing it all together](#bringing-it-all-together)
    - [TL;DR](#tldr)
  - [Running jobs on the cluster](#running-jobs-on-the-cluster)
    - [Why and when do I use the cluster?](#why-and-when-do-i-use-the-cluster)
    - ["Embarassing" parallelism](#embarassing-parallelism)
    - [How to run jobs on the cluster with job scripts](#how-to-run-jobs-on-the-cluster-with-job-scripts)
    - [How to run jobs on the cluster with interactive terminal sessions](#how-to-run-jobs-on-the-cluster-with-interactive-terminal-sessions)
    - [Remote desktop access on the cluster](#remote-desktop-access-on-the-cluster)
    - [OpenOnDemand (Jupyter notebooks, VS Code, Remote Desktop)](#openondemand-jupyter-notebooks-vs-code-remote-desktop)
  - [Software on the cluster](#software-on-the-cluster)
    - [Python environments in the cluster](#python-environments-in-the-cluster)
      - [`virtualenv`](#virtualenv)
      - [Anaconda/Miniconda](#anacondaminiconda)
      - [How to install conda miniforge](#how-to-install-conda-miniforge)
      - [Using conda environments in batch scripts](#using-conda-environments-in-batch-scripts)
- [Tips and Tricks](#tips-and-tricks)
- [Getting help](#getting-help)


# The Unige Clusters: Baobab, Yggdrasil, and Bamboo

The University of Geneva hosts and manages three computing clusters, two of which are (at the time of this writing) available to everyone to use:
 - Baobab, the largest cluster.
   - Baobab is hosted at Uni Dufour, the primary admin center of Unige, and has the largest number of computing resources (CPU and GPU alike) available
 - Yggdrasil, the astronomy cluster (open to all use however)
   - Yggdrasil is hosted near Versoix and is a smaller cluster with fewer CPU and GPU resources. Data between Baobab and Yggdrasil is not synced.
 - Bamboo, the Biotech cluster
   - Bamboo has been in the works for several years and is now online. It is located at Campus Biotech. It's currently not clear whether this cluster will eventually replace Baobab or not, but the initial plan was to have it do so.

The official cluster documentation can be found [at the Unige HPC docs website](https://doc.eresearch.unige.ch/). This document is meant to introduce you to how clusters in general work, as the official documentation assumes some degree of familiarity with HPC systems. **For specifics on how to use the Unige clusters, you should refer to the official documentation.**

You can also learn about specific commands using the `man` linux command. This is a general tool to read the `man`ual for any given linux command. For example, to read the manual for the `sbatch` command you would type `man sbatch` into the terminal.

**NOTE:** Since January 2025 cluster usage is billed to the lab (about 0.016 CHF per core-hour equivalent, beyond a free yearly allocation). Billing is based on the cores, memory and GPUs you *request*, so be deliberate about how you use the clusters and try not to waste resources. See [[Cluster usage: running many jobs and billing|Cluster-usage-jobs-and-billing]] for how billing works and how to check the lab's usage.

## Why bother with the cluster?

This document is a long read, and learning to use clusters for computing is a time-consuming task. Why bother?

Once you know how to use a cluster, entireley new possibilities open up for your research. You can run analyses that would take days on your laptop in a few hours, or run **analyses that would be impossible on your laptop**. You can also run many analyses at the same time, and not have to worry about your laptop being tied up for days at a time.

Once you know how to use a cluster the time it takes to convert an existing script or analysis to run on the cluster is usually very short. The time it takes to learn how to use the cluster is usually a few days, and the time it takes to convert a script to run on the cluster is usually an hour at most.

## How clusters work

In general a compute cluster can be thought of as a big herd of individual computers. Clusters often have 500+ "Nodes", which are actually rack-based computers something like this:

<p align="center">
<figure><img src="assets/hpc-cluster-datacenter.jpg" width="400"/><br><br/><figcaption>A typical example of what part of a supercomputer will look like. Each of the red "slices" within a single rack is a single node in the cluster.</figcaption></figure>
</p>

<br></br>
Nodes in a cluster, i.e. individual machines, may not always have the same hardware (number of CPUs, RAM, GPU, etc.) but are all accessible through the cluster system.

Every node in the cluster is **fully interconnected** with all of the other nodes, and they share a **common file system, operating system, and software stack**. This means that you can run a program on any node in the cluster and access the same data and software as you would on any other node.

### The login node

The herd of nodes is managed by the **login node**, which is a special node that should **never be used for computation**. The login node is the only node that you can directly log into, and it is used to submit jobs to the cluster. Accessing any other node will depend on whether you have been allocated a job from the login node.

The login node is shared by all users, and can be accessed from anywhere on the internet. This means that you can submit jobs to the cluster from your laptop even when not at the Uni. The login node is also the only node that has access to the internet, so you can use it to download data or software that you need for your jobs. However, you should **never** run computations on the login node, as this will slow down the login node for everyone else.

### The scheduler

The login nodes hosts a **scheduler** (which also lives on a few other hidden management nodes), which is a program that manages the allocation of jobs to the nodes in the cluster. The scheduler is responsible for making sure that all jobs are run in a fair and efficient manner, and that no single user can monopolize the cluster.

The scheduler will take care of starting your job on the cluster, and will also take care of stopping your job when it is done. The scheduler will also take care of making sure that your job has access to the resources that it needs, and that your job is not interrupted by other jobs. If you request an allocation with 500GB of RAM, for example, it will make sure you have access to a node with that much memory.

All Unige clusters use a program called **SLURM** as the scheduler. You can only interact with SLURM from the command line, and it offers many utilities for managing your jobs.

### Partitions

Within the cluster there are different **partitions** for different types of jobs that you can run. Depending on whether you need only a few CPUs for a very long time, many CPUs for a shorter amount of time, or GPUs you will select different partitions.

Partitions are groups of nodes within the cluster that are tasked with dealing with different types of jobs. Each partition has a separate queue, and when you request a job allocation from the SLURM scheduler your job will be placed in the queue for the partition that you requested. When there are enough available machines for your job to run, the scheduler will start your job on those machines, after the previous jobs in the queue have been allocated.


### Storage

The cluster has a **shared file system** that is accessible from all nodes in the cluster. This means that you can store your data on the shared file system and access it from any node in the cluster. The shared file system is also accessible from the login node, so you can use it to store your data and software.

There are several components to the shared file system, but without getting into particulars there are two directories you can rely on no matter what you're doing:
 - The **home directory** is where you should store your code and scripts. This directory is backed up regularly, and you should only keep up to about 200GB of data here (the cluster admins get ornery otherwise). This can be found at `/home/$USER/` and is the default directory when you log in.
  - The **scratch directory** is where you should store your large data or intermediate analysis results. This directory is not backed up, and you can store as much data as you want here. This can be found at `/home/$USER/scratch/`.

Because the cluster relies on a **network file system**, it will be slower to access data sometimes than you're used to. This especially happens when you need to access a very large number of small files. More on this later.

### Bringing it all together

So in summary, the cluster consists of a:
 - Login node, which you can use to submit jobs, download data and software, and manage your files
 - Scheduler, which manages the allocation of jobs to the nodes in the cluster and takes job requests from the login node
 - Partitions, which are groups of nodes that are tasked with dealing with different types of jobs and have separate queues
 - Network file system, which is accessible from all nodes in the cluster and is used to store your data and software

This diagram is taken from the UConn HPC documentation, but it's a good representation of how a cluster works in general:

<div style="text-align: center;">
<img src="assets/example_cluster_arch.jpg" width="600"/> 
</div>

### TL;DR

Suppose we request an allocation in the `shared-cpu` partition with three nodes. The arrangement of the cluster machines looks something like this:

```mermaid
flowchart LR
    subgraph login [Login Node]
        direction TB
        A(User terminal) --> B(SLURM Scheduler)
    end
    subgraph nodes [Compute Nodes]
        subgraph part1 [Partition shared-cpu]
            p1N1[Node 1]
            p1N2[Node 2]
            p1N3[Node 3]
            p1N4[Node 4]
            p1N5[Node 5]
            p1N6[Node 6]
        end
        subgraph part2 [Partition shared-gpu]
            p2N1[Node 1]
            p2N2[Node 2]
            p2N3[Node 3]
            p2N4[Node N]
        end
    end
user["`**Your computer**`"]-->|SSH| A
DB[(Home & Scratch BeeGFS)] -.- login
DB -.- nodes
soft[(Software via `module`)] -.- login
soft -.- nodes

B ==> p1N1
B ==> p1N2
B -.-> p1N3
B ==> p1N4
B -.-> p1N5
B -.-> p1N6
B -.-> p2N1
B -.-> p2N2
B -.-> p2N3
B -.-> p2N4

```
The user logs in via SSH to the login node and creates a terminal, which has access to the Home and Scratch directories. They request the allocation via the scheduler on the login node (and others). The Scheduler is connected to all the nodes (dotted arrows) and allocates the three nodes for the user (thick lines) from the `shared-cpu` partition, which also has access to the Home/Scratch database.

## Running jobs on the cluster

Knowing all this, we can consider how to actually run jobs on the cluster. But before that a question arises: **why would you want to run jobs on the cluster in the first place?**

### Why and when do I use the cluster?

Cluster computing is useful for a few reasons:
 - **Parallel computing**: If you have a job that can be split into many smaller jobs that can be run at the same time, you can run them all on the cluster and get your results faster.
 - **Large memory requirements**: If you have a job that requires more memory than your laptop or desktop can provide, you can run it on the cluster. Cluster nodes can have up to 1TB of RAM.
 - **GPU computing**: If you have a job that requires a heavy-duty GPU, you can run it on the cluster.
 - **Long running jobs**: If you have a job that will take a long time to run, you can run it on the cluster and not have to worry about your laptop or desktop being tied up for a long time. You can also run jobs that will take days or weeks to run.

The usual trend among people in neuroscience is to just let jobs run on their laptop/desktop for a few days when necessary. This really slows down the pace of results, and can also mean that you only discover after a few days that you made a mistake in your code. 

In general, I personally find that **if a script or analysis takes more than 1 hour to run on my machine, I should be running it on the cluster**. 

How much faster a job will run on the cluster depends on your **bottleneck** within the script. Some analyses require a lot of computation to run, and so they are **CPU-constrained**. Other jobs might require a very large amount of RAM. On desktops and laptops when the machine runs out of RAM it starts using swap space (or paging to disk) which is much slower. These jobs are **memory-constrained**. Finally, some jobs require a lot of data to be read from disk, and so they are **I/O-constrained**.

Generally you can see improvements of 10-100x speed on CPU-constrained tasks, and variable speedups on memory-constrained tasks. I/O-constrained tasks will not see much improvement, and may even be slower on the cluster. Usually the best option there is to optimize your code to read less data from disk, or to use a different storage system (SSD instead of HDD, for example).

### "Embarassing" parallelism

One of the most common reasons to use the cluster is for **parallel computing**. This is when you have a job that can be split into many smaller jobs that can be run at the same time. This is called **embarassing parallelism** because it's so easy to do. Personally 95% of the jobs I run on the cluster are embarassingly parallel, and usually there is some way to make most computationally-intensive tasks embarassingly parallel.

A key aspect of embarassingly parallel computing is that the **individual tasks don't need to talk to one another.** Some examples of this are fitting a model to many different datasets, running the same analysis on many different subjects, or running the same analysis with many different parameters. Instead of running these tasks in a big for loop on your laptop, you can run them all at the same time on the cluster as separate jobs.

If you cannot split your task into many independent smaller tasks, you may have a job that is either:
 - Inhenrently serial, and cannot be parallelized. This is when you have a job that requires the output of one step to be the input of the next step. These jobs will not run faster on the cluster.
 - Requires general **distributed computing** techniques, and involves tasks that can be run in parallel but must communicate with one another.

In the first case you may be able to optimize your code to run faster, or you may just have to accept that the job will take a long time to run.
 
In the second case you are now staring into the abyss. This is kind of like the trolley problem for your own time and sanity. You will either give up on distributing the task and suffer from slow results, or sacrifice your sanity and time to learn how to use complex distributed computing techniques like MPI, Dask, Ray, or Spark. There is no good outcome, only less bad ones.

### How to run jobs on the cluster with job scripts

> For ready-to-use bash patterns (job arrays over subjects, parameter grids, dependencies), partition time limits and **billing**, see [[Cluster usage: running many jobs and billing|Cluster-usage-jobs-and-billing]].

To run a job on the cluster you will need to:
 - Write a script that you want to run on the cluster
 - Write a **job script** that tells the scheduler how to run your script
 - Submit your job script to the scheduler

The job script is a shell script that tells the scheduler what resources your job needs, how long your job will run, and what program your job will run. The job script is written in a language called **bash**, which is the default shell on Unix systems.

Job scripts are usally quite simple, and contain a header that tells the scheduler what resources your job needs, and a body that tells the scheduler what script your job will run. Here is an example of a job script that runs a Python script:

```
#!/bin/bash
#SBATCH --job-name=my_job
#SBATCH --output=my_job.out
#SBATCH --error=my_job.err
#SBATCH --time=1:00:00
#SBATCH --mem=1G
#SBATCH --cpus-per-task=1
#SBATCH --partition=shared-cpu

python my_script.py arg1 arg2
```

The header specifies what the job will be called, what file the output of the script will be written to (whatever you would normally see on the terminal if you run it locally), where any errors will go if they occur, how long the job will be allocated to run (this is an **upper bound**, it can run less than that but will be forcefully stopped after that time), how much memory the job will need (1GB), how many CPUs the job will need (only 1), and what partition the job will run on.

At the end of the job script is the command that will run your script. In this case it's running a Python script called `my_script.py`. This is a script that takes several arguments (in this case `arg1` and `arg2`). You can run any program you want in the job script, as long as it's installed on the cluster.

This job script is then **submitted to the scheduler** using the `sbatch` command. This command will take the job script as an argument, and will submit the job to the scheduler. The scheduler will then allocate resources to the job, and will start the job on the cluster.

```
sbatch my_job.sh
```

You can then check the status of your job using the `squeue` command. This will show you all of the jobs that are currently running on the cluster, and will show you the status of your job. This command by default will dump a list of all jobs running on the cluster on all partitions. You can filter this down using the `--partition=partition_name` flag to see only a specific partition, and the `--user=$USER` flag to see only your jobs.

```
$ squeue --user=gercek
JOBID  PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
    1 shared-cpu   my_job   gercek  R       0:10      1 node1   
```

This output indicates that the job `my_job` is running on the `shared-cpu` partition, and has been running for 10 minutes. The job is running on the node `node1` and is only using one node. The `ST` column indicates status, and the `R` indicates that the job is running.

When the job is done, the output and error files will be written to the files that you specified in the job script. You can then look at these files to see the output and errors of your job.

For a detailed list of partitions and their limits (run time, number of CPUs, etc.) you can use the `sinfo` command. This will show you all of the partitions on the cluster, and will show you the limits of each partition. You can also check the [HPC documentation here.](https://doc.eresearch.unige.ch/hpc/slurm#partitions)


### How to run jobs on the cluster with interactive terminal sessions

Sometimes you may want to access many CPUs, GPUs, or a lot of memory interactively. This is useful when you are debugging a script, or when you are running a script that requires a lot of resources and you want to see the output in real time. It's not ideal to run this kind of task in a job script because you won't be able to run commands interactively.

You can request resources from the scheduler for an interactive session using the `salloc` command. This command will take the same arguments as the `sbatch` command's header, and will allocate resources to you interactively. You can then run commands on the allocated resources as if you were running them on the login node.

For example, here we can request an interactive session with 4 CPUs and 8GB of memory on the debug partition, which is reserved for very short testing jobs (<15m):

```
gercek@login2:~$ salloc -c4 --mem=8G -t 00:10:00 -p debug-cpu
salloc: Pending job allocation 10020179
salloc: job 10020179 queued and waiting for resources
salloc: job 10020179 has been allocated resources
salloc: Granted job allocation 10020179
salloc: Waiting for resource configuration
salloc: Nodes cpu001 are ready for job
gercek@cpu001:~$
```

Notice that the prompt has changed in the final line, indicating that you are now on the node `cpu001`. You can now run commands on this node as if you were running them on the login node. When you are done with the interactive session you can exit the session using the `exit` command.

### Remote desktop access on the cluster

The Unige clusters also support remote desktop access of the clusters using a program called X2Go. This is useful when you need to run a program that requires a graphical interface, such as FreeSurfer. You can install X2Go on your laptop or desktop, and then connect to the cluster using the IP address of the login node. **Note that by default this will create the graphical interface on the login node! Don't run any computation here!**

If you would like to run e.g. FreeSurfer on a compute node, you can open an X2Go session on the login node, and then open a terminal and use the same `salloc` request as above. The session will automatically switch to the compute node once your allocation is granted.

**I recommend against using this feature**. X2Go on the Unige clusters is very unstable in my experience, and you will often find that your session will crash or freeze. It's much better to run your jobs using job scripts or interactive sessions.

OpenOnDemand, discussed in the next session, also supports remote desktops. This is much more stable from a brief test I ran, and if you want to run GUI applications this seems to be a very nice option!

### OpenOnDemand (Jupyter notebooks, VS Code, Remote Desktop)

A new and experimental feature on the cluster is a service called "OpenOnDemand" which allows for a web-based interface for launching a number of pre-built apps including Jupyter notebooks and a VS Code like instance. This is a great way to run code interactively on the cluster, and is especially useful for running code that requires a interactive plotting in a jupyter framework.

[The documentation for using the service is here](https://doc.eresearch.unige.ch/hpc/how_to_use_openondemand)

OpenOnDemand is now available on all three clusters: [Baobab](https://openondemand.baobab.hpc.unige.ch), [Bamboo](https://openondemand.bamboo.hpc.unige.ch) and [Yggdrasil](https://openondemand.yggdrasil.hpc.unige.ch). Note that you will need to log in with your Unige account (via SWITCH edu-ID).

If you are completely new to the cluster but only need to run a single job with more CPU/Memory than you would usually have access to, this could be a nice option to keep a familiar desktop environment while getting what you need.

## Software on the cluster

Most software on the cluster is supported through the `module` command. This command allows you to load and unload software packages that are installed on the cluster. You can see a list of all available software packages using the `module avail` command, and you can load a software package using the `module load` command. 

However, with python it is often necessary to use virtual environments if you have many packages you want to use. Skip to the next section for more information on how to use virtual environments.

For the rest of the software on the cluster, many times software will have dependencies that need to be loaded as well. For a given software package, e.g. Pytorch, you can run:

```
# module spider module spider PyTorch/1.12.1-CUDA-11.7.0
----------------------------------------------
  PyTorch: PyTorch/1.12.1-CUDA-11.7.0
----------------------------------------------
    Description:
      Tensors and Dynamic neural networks in Python with strong GPU acceleration. PyTorch is a deep learning framework that puts Python first.


    You will need to load all module(s) on any one of the lines below before the "PyTorch/1.12.1-CUDA-11.7.0" module is available to load.

      GCC/11.3.0  OpenMPI/4.1.4
```

This will show you the dependencies that need to be loaded before you can use PyTorch. You can then load these dependencies using the `module load` command, and then load PyTorch:

```
$ module load GCC/11.3.0 OpenMPI/4.1.4
$ module load PyTorch/1.12.1-CUDA-11.7.0
```

If you run a batch script (see above) you must load these modules within the script itself first before calling any command that requires them. If you want to use PyTorch you would need to have a separate line before `python my_script.py` that loads the PyTorch module.

### Python environments in the cluster

Often a project will require a specific set of python packages that are not easily available on the cluster. In this case you can use a **virtual environment** to install the packages you need. A virtual environment is a self-contained directory that contains a Python installation for a particular version of Python, plus a number of additional packages.

Two options exist for managing a virtual environment: the `virtualenv` command or the `conda` command. Often this boils down to a matter of preference, and my preference is for `conda`. 

#### `virtualenv`

A brief guide on how to use the `virtualenv` system can be found [on the HPC documentation](https://doc.eresearch.unige.ch/hpc/applications_and_libraries#custom_python_lib) but as I have not used it, I can't offer much more advice. It works very similarly to `conda`, except that you must usually use `source ./virtual_env_folder/bin/activate` to activate the environment rather than `conda activate myenv`, and you can only use `pip` as a package manager.

#### Anaconda/Miniconda

Conda and it's related cousins can be installed directly into the user's home directory with no problems.

Conda functions as **both an environment manager as well as a package manager** for python, and does a better job of handling dependencies than the native `pip` functionality that ships with python. For example, when installing a new package Conda will check the dependency versions of that package against already installed versions, and adjust the installed versions if possible. `pip` will not do this. This often, however, comes at the cost of longer time spend on resolving dependencies as compared to `pip`.

Conda also supports multiple **channels** for package installation. This is so that, for example, if you are installing PyTorch you can also install the versions of (made-up example) SciKit-Learn which have been modified by the PyTorch team to work better with their package. This is useful in a variety of contexts, and makes GPU support easier.

By default vanilla Anaconda (from Continuum IO) **uses only the official Continuum channel**. The community-managed repository **conda-forge**, is not supported. This channel is far more complete and active than the official channel, and generally is preferable. For this reason I will show you how to install **miniforge**, a conda-like manager which by default relies only on conda-forge packages.

#### How to install conda miniforge

[At this link](https://github.com/conda-forge/miniforge) you will find the latest version of miniforge and a full installation guide for how to install the manager. This is almost a turn-key solution, and once you have the system installed you can use Conda as you please to make new environments.

#### Using conda environments in batch scripts

When you submit a batch script to the scheduler to run, you must be able to activate the conda environment that you need for your script. This unfortunately is not as easy as running `conda activate myenv` because **SLURM jobs using a script do not first run your `~/.bashrc` file**. 

The workaround, however, is very simple: You just need to make sure to activate conda itself first. Adding these two lines will work perfectly:

```
source ~/PATH_TO_CONDA_INSTALL/bin/activate
conda activate myenv
```

after this you can use `python myscript.py` and have all the usual environment packages you expect.

# Tips and Tricks

## Using archives for faster python loading

This may have been mentioned before, but I've been using this workaround to avoid loading custom Python environments file-by-file from BeeGFS network directories. For large environments it can speed up the initial imports to run a script by an order of magnitude. There are shortcut bash functions at the end of this post as well to make it simpler.

The trick is to essentially build a virtual environment in the `/tmp` directory which uses local storage, and then package the environment directory into an archive in the home directory. You then unpack that archive (one file access, fast) to `/tmp` as the prelude to any job instead of loading the environment from the network (many file accesses, slow).

### TL;DR

- Build your environments in fast local storage at `/tmp`
- Use `7z` or another tool to archive your environment into a single file that's fast to access
- Whenever a job runs unpack that archive to the node's `/tmp` so you don't need to access network files for every `import mypackage` statement
- Speeds up complex environments (>1000 python files) tremendously, reduces load on BeeGFS metadata servers by making only one request instead of >1000.
- Shortcut functions at the end for one environment or many
- **Key caveats:** Cannot port archives between clusters (don't know why), archiving environments with large files like CUDA toolkit libs can make this take up lots of home directory space

### Step 1: Building a virtual environment
I've only tested this method with `venv` and `uv venv` (highly recommend the latter for faster package management, [see Astral UV for details](https://docs.astral.sh/uv/)) but it should in principle work with anaconda provided you specify the paths to be the same. If you want to use UV, you will first need to [install Rust](https://www.rust-lang.org/tools/install) on your session. You can then install UV via Cargo by using this command : `cargo install --git https://github.com/astral-sh/uv uv`. (Simpler: the [official standalone installer](https://docs.astral.sh/uv/getting-started/installation/) `curl -LsSf https://astral.sh/uv/install.sh | sh` needs no Rust, see [[Cluster usage|Cluster-usage-jobs-and-billing]].)

Replace `uv venv` with `venv` if you don't have UV. If you use conda, you will need to create a new conda installation in `/tmp` at this stage.

You start by creating a virtual environment in the `/tmp` directory which lives in local disk storage on the cluster:

```bash
$ cd /tmp
$ uv venv MY_ENV_NAME -p 3.10  # This creates a python 3.10 venv, adjust as needed. Make sure not to use the default .venv name!
$ cd MY_ENV_NAME && uv pip install PKG1 PKG2  # Install as usual until your environment is  ready
```
Verify that you have all the packages you need for your cluster jobs in that environment before step 2.

### Step 2: Archiving

I use 7zip since it's already on the cluster to archive the environment folder. This would also work with tarballs, but I know 7z better and so used that. Also for very large environments such as those using CUDA compression is nice and 7z natively supports parallel compression unlike the default bzip.

```bash
$ 7z a -mx0 $HOME/MY_ENV_NAME.7z /tmp/MY_ENV_NAME
```

The `a` indicator tells 7zip to append new files to the archive if it exists, and `-mx0` indicates no compression (copy mode).

### Step 3: Unpacking

Because the `/tmp` local storage directory is not shared across nodes, the archive will need to be unpacked for each job. This can be done as follows:

```bash
$ 7z x $HOME/MY_ENV_NAME -o /tmp/
```

After this using `source /tmp/MY_ENV_NAME/bin/activate` as usual will set up the environment correctly.

### Step 4: New packages

Installing new packages and modifying the environment is very simple: If you are only appending new packages, the command from step 2 will work again after unpack the environment to `/tmp` and installing the new packages. If you remove packages it might be necessary to delete the existing archive and build from scratch.

### Handy alias and shortcut commands: Only one environment

You can use a set of simple aliases in your `.bashrc` (how it works: [[Your .bashrc|Customizing-your-bashrc]]) to speed up the process of doing the above for virtual environments. These work if you have a single environment that you use for everything on the cluster. If you have multiple environments you'll need the functions in the next section. Make sure to change the environment and file names!

```bash
alias vpack="7z a -mx0 $HOME/MY_ENV_NAME.7z /tmp/MY_ENV_NAME/"
alias vunpack="7z x $HOME/MY_ENV_NAME.7z -o/tmp/"
alias vact="source /tmp/MY_ENV_NAME/bin/activate"
```

For Anaconda you can replace the env name with with a conda installation in `/tmp`. Be warned that if you have CUDAtoolkit installations in your conda environments using 0 compression is not a good idea! The archives will be several GB. Set `-mx` to be 1 or greater in that case, and use `-mmt` to set multiple cores for compression/extraction for speed. Even then, it still may not be an advantage to use this trick.

### Shortcuts: Multiple environments

These functions can be added to the bashrc to handle multiple environments as arguments. If you use anaconda this is not possible since all environments live in the same folder structure. In the conda case the above aliases are enough.

```bash
function vpack {
    if [ -n "$1" ]; then
        if [ -d "/tmp/$1" ]; then
            7z a -mx0 "$HOME/$1.7z" "/tmp/$1"
        else
            echo "Error: Directory does not exist in /tmp, cannot create archive"
            return 1
        fi
    else
        echo "Error: No virtual environment name specified."
        return 1
    fi
}

function vunpack {
    if [ -n "$1" ]; then
        if [ -f "$HOME/$1.7z" ]; then
            7z x "$HOME/$1.7z" -o/tmp/
        else
            echo "Error: Environment archive does not exist in $HOME. Cannot unpack archive."
            return 1
        fi
    else
        echo "Error: No virtual environment name specified."
        return 1
    fi
}

function vact {
    if [ -n "$1" ]; then
        if [ -f "/tmp/$1/bin/activate" ]; then
            source "/tmp/$1/bin/activate"
        else
            echo "Error: Environment does not exist in /tmp. Cannot activate. Did you unpack first?"
            return 1
        fi
    else
        echo "Error: No virtual environment name specified."
        return 1
    fi
}
```

### Using this in a job script

Below is an example script and output using the above

```bash
#!/bin/bash
#SBATCH --job-name=pyenv-test
#SBATCH --time=00:01:00
#SBATCH --partition=debug-cpu
#SBATCH --output=testpyenv.out

source $HOME/.bashrc  # Necessary for commands to work: script doesn't source anything normally
                      # (if your .bashrc starts with an interactive-only guard, source the file holding vunpack/vact instead, see the wiki page Customizing-your-bashrc)
vunpack MY_ENV_NAME
vact MY_ENV_NAME
echo "Using python at $(which python)"
python --version
```

## Accessing data on NASAC

### Step 1: Mounting NASAC on the HPC

To access the data, you need to use GIO as described in the [Unige HPC documentation](https://doc.eresearch.unige.ch/hpc/storage_on_hpc#cluster_storage). 
1. Create a `credentials` file containing:

```
username=YOURUSERNAME
domain=isis.unige.ch
password=YOURPASSWORD
```

2. Launch `dbus` and mount the NASAC share: 

```bash
$ dbus-launch bash
$ gio mount smb://isis.unige.ch/nasac-m2/m-NeuroLingo < path/to/.credentials # feed the credential file to avoid writing them manually each time.
```
3. The share will be mounted on `/run/user/your_uid/gvfs/`, You can see if  the mount was successful with `ls /run/user/$UID/gvfs/`. 

### Step 2: Copy data from NASAC

You **should not** run analyses directly on NASAC data. Instead, copy the necessary files to your scratch directory using rsync:

```bash
$ rsync -ru --progress /run/user/$UID/gvfs/.../data_dir $HOME/scratch/
```
The -u flag tells rsync to only copy files that differ between source and destination. Avoid the -a (archive) flag, it will cause errors on Windows-based SMB shares (like the NASAC).

### Step 3: Push results back

After completing your analysis, you can use the same rsync method to copy your results back to NASAC:

```bash
rsync -ru --progress $HOME/scratch/results_dir /run/user/$UID/gvfs/.../destination/
```

### Using an sbatch file

To automatize the data transfer, you can write an sbatch file like in the example script below. You can just invert the source and destination to pull data. 

```bash
#!/bin/bash
#SBATCH --job-name=xxx
#SBATCH --time=00:30:00
#SBATCH --partition=shared-cpu
#SBATCH --output=xxx-%j.out
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=2
#SBATCH --mem=16GB

# Define source and destination
SRC="$HOME/scratch/path/to/data/"
DEST="/run/user/your_uid/gvfs/smb-share:server=nasac-m2.unige.ch,share=m-neurolingo/path/to/data/"

dbus-launch gio mount smb://nasac-m2.unige.ch/m-NeuroLingo < path/to/.credentials
rsync -rouP $SRC $DEST # -o to keep ownership info, -P for progress
```
Don't forget to run the file with `sbatch`. 

# Getting help

Your first place to look for help should be the documentation! The [Unige HPC documentation](https://doc.eresearch.unige.ch/) is very good, and has a lot of information on how to use the cluster. The man pages for the SLURM commands are also very helpful, and can be accessed using the `man` command. 

If you absolutely cannot find an answer in the documentation, you can also ask for help on the [HPC community forums](https://hpc-community.unige.ch/), where you can ask questions and get help from other users of the cluster as well as the admins. Finally, the nuclear option is to email the cluster admins at `hpc@unige.ch`.