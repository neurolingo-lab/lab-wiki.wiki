# Using many machines to parallelize

After reading [[Parallel processing in Python: CPU]] (which you should read first unless you're very familiar with it) it's natural to ask: what if I need more power than my desktop/laptop can provide?

This is when it becomes necessary to use multiple machines to distribute the workload of heavy computation. Often this is done on a compute cluster in academia, but sometimes cloud platforms are used as well (which will not be covered here).

This guide will aim to show you easy ways to split computation across many instances on a SLURM cluster using Python and bash scripts.

## "Embarassing" parallelism

This is a form of parallelism which is simple in nature: If you have many computations which can be done independently of one another, parallelizing them is considering "embarassing" because it is so easy! For example, if you would like to fit a model to many different subjects then parallelizing so that each subject is fit on a different cluster node is a very simple process that yields huge gains.

In general there are many place in most researchers' code that can be embarassingly parallel. Take this toy example:

```python
results = []
for subject in subjects:
    results.append(my_very_complicated_analysis(subject))
```

Since every run of the analysis is independent, you can easily split the for loop across machines. However this case would be more complicated to parallelize:

```python
results = []
last_result = None
for curr_data in all_data:
    result = my_complicated_analysis(curr_data, last_result)
    last_result = result
    results.append(result)
```

Because each step relies on the result of the prior step, you can't paralellize across machines (this is a sequential analysis). You may however be able to parallelize steps within the complicated analysis, but unless they take >10m to run it's often going to take longer on the cluster because of overhead (queue time, spinning up an allocation, loading python, etc). Dask can sometimes yield improvements in the latter case but is a huge pain.

# Splitting up a loop: The basic flow

When we want to split up a loop into many machines, the simplest and best method is often to break out the slow loop into it's own script, then run that using the cluster. Let's look at a simple example (This is far too light of a script to bother using the cluster normally):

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
