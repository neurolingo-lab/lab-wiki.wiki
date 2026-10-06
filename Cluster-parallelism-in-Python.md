# Using many machines to parallelize

After reading [[One-machine parallelism in Python|One‐machine-parallelism-in-Python]] (which you should read first unless you're very familiar with it) it's natural to ask: what if I need more power than my desktop/laptop can provide?

This is when it becomes necessary to use multiple machines to distribute the workload of heavy computation. Often this is done on a compute cluster in academia, but sometimes cloud platforms are used as well (which will not be covered here).

This guide will aim to show you easy ways to split computation across many instances on a SLURM cluster using Python and bash scripts.

## "Embarrassing" parallelism

This is a form of parallelism which is simple in nature: If you have many computations which can be done independently of one another, parallelizing them is considering "embarrassing" because it is so easy! If you would like to, for example, fit a model to many different subjects then you could use a separate machine to fit each one. This is a simple process that yields huge gains.

In general there are many places in most researchers' code that can be embarrassingly parallel. Take this toy example:

```python
results = []
for subject in subjects:
    results.append(my_very_complicated_analysis(subject))
```

Since every run of the analysis is independent, you can easily split the for loop across machines. Each machine would compute an iteration at the same time.

The case below, however, would be more complicated to parallelize:

```python
results = []
last_result = None
for curr_data in all_data:
    result = my_complicated_analysis(curr_data, last_result)
    last_result = result
    results.append(result)
```

Because each step relies on the result of the prior step, you can't paralellize across machines (this is a sequential analysis). You may however be able to parallelize steps within the complicated analysis, but unless they take >10m to run it's often going to take longer on the cluster because of overhead (queue time, spinning up an allocation, loading python, etc). Dask can yield improvements in the latter case but is complicated and difficult to deploy.

# Splitting up a loop: The basic flow

When we want to split up a loop into many machines the simplest and best method is often to break out the slow loop into it's own script. Then we can run that script using the cluster. Let's look at a simple example:

```python
import numpy as np
import itertools as it

# Let's create some big arrays to perform computation on
arrays = [np.random.randn(1000, 1000) for i in range(100)]

# We want to compute the dot product for every possible pair of arrays in that 100, so lets make a grid of pairs
pairs = list(it.product(range(100), range(100)))

results = []
for i, j in pairs:
    results.append(arrays[i] @ arrays[j])
```

Now this would normally take about 25 minutes to run on a laptop, and uses all of the CPUs of the machine natively thanks to Numpy. It would, however, use about 100GB of memory so most computers can't handle it.

Each individual loop is very, very fast in this script. If we were to split into each iteration we would burn a tremendous amount of time per iteration creating a new job. We will instead split the computation into 5 "chunks", so that there each processing job is long enough to not have a huge overhead cost of starting up. Each of these chunks should have access to multiple CPUs, ideally, since Numpy is multi-core. 

This example requires this "chunking", but if each inner step of your loop is already slow (>20m to run) then you can safely ignore the chunking components of the example.

The basic steps we will perform are:
1. Set up the script so that it can take in command-line arguments to know which chunk of data to process
2. Put in a logic to save the output of the script
3. Write a batch script for SLURM that will run the appropriate number of chunks
4. Run the script
5. Collect the saved outputs

## Modifying the script

First we need to save our inputs, since we're generating them from scratch. In your case if the inputs are existing data, such as recordings or task information you won't need to do this.

```python
import numpy as np
import pickle

arrays = [np.random.randn(1000, 1000) for i in range(100)]

with open("mydata.pkl", "wb") as fw:
    pickle.dump(arrays, fw)
```

Now we have a file that contains all our arrays.

We can now modify the script to take arguments from the command line when it is run. There are several ways to do this, but the most informative and easy is `argparse` which is a built-in library. More detailed documentation on `argparse` [can be found in the Python documentation](https://docs.python.org/3/library/argparse.html), such as how to create required arguments and boolean flags.

We want the script to take the chunk size per chunk, the identity of the chunk we want it to process, and the location of the file containing our arrays:

```python
import numpy as np
import itertools as it
import argparse
import pickle

parser = argparse.ArgumentParser(
    prog="ChunkedScript",
    description="Takes a chunk of the data file and performs the pairwise products"
)

parser.add_argument("chunknum", metavar="N", type=int, help="The chunk number to process (starting at 0)")
parser.add_argument("chunksize", metavar="S", type=int, help="The size of each chunk")
parser.add_argument("datafile", metavar="filename", type=str, help="The data file to process")

args = parser.parse_args()

with open("mydata.pkl", "rb") as fr:
    arrays = pickle.load(fr)

pairs = list(it.product(range(100), range(100)))  # Define the possible pairs
start_idx = args.chunknum * args.chunksize
end_idx = (args.chunknum + 1) * args.chunksize
currpairs = pairs[start_idx:end_idx]

print(f"Calculating pairs from {start_idx} to {end_idx}")

results = []
for i, j in currpairs:
    results.append(arrays[i] @ arrays[j])

with open(f"chunk_{args.chunknum}.pkl", "wb") as fw:
    pickle.dump(results, fw)
```

Now we can easily call the script from the terminal to process our data. For example, if we wanted to calculate chunk 2 when the chunk size is 2000:

```
$ python ./myscript.py 2 2000 ./mydata.pkl
Calculating pairs from 4000 to 6000
```

## Generating a batch script for SLURM

We now need to make a batch script for the SLURM scheduler. More details can be found in the article about [[Unige clusters]].

SLURM supports a feature called "job arrays" which makes embarrassing parallelism like this very simple to implement. Let's look at an example:

```bash
#!/bin/bash
#SBATCH --job-name=myscript_run
#SBATCH --array=0-4
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=4G
#SBATCH --time=00:05:00
#SBATCH --partition=shared-cpu

source ~/miniforge/bin/activate
python myscript.py ${SLURM_ARRAY_TASK_ID} 2000 ./mydata.pkl
```

The third line, `--array=0-4`, tells SLURM that we want 5 jobs with indexes 0, 1, 2, 3, and 4. Each of these jobs will have access to the bash environment variable `SLURM_ARRAY_TASK_ID` which tells them which number they are in the array. We can use this array to processes each chunk, then.

> More array patterns (one task per subject from a `subjects.txt` file, throttling with `%10`, re-running failed tasks, chaining a group analysis with `--dependency`) and what each job costs: [[Cluster usage: running many jobs and billing|Cluster-usage-jobs-and-billing]].

All we need to do now is run this batch script:

```bash
sbatch myjob.sh
```

and the cluster will handle the rest of the allocation, spinning up of jobs, and completion of jobs.

We can then merge the results as necessary (although in this case we really shouldn't: it would result in a file that is 75GB!) and perform analysis.

# When parallelism can't be embarassing

This section will be filled out eventually. The basic message will be that if you can't neatly split across data, you need tools like `dask` to allow for communication between machines on a cluster. If you need this info now, please look at `dask.distributed` and `dask_jobqueue` for more information.