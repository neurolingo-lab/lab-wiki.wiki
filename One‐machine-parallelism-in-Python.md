# Using multiple cores

The best way to approach parallelization of tasks in Python is to code with parallel processing in mind from scratch:
 - Functionalize everything that can reasonably be functionalized. If you use a chunk of code more than two or three times (even across your entire project) it often can benefit from being a function. This makes it easier down the line to write new scripts as well.
 - If you need to use for loops to accomplish anything computationally intensive (if it takes the loop more than 1-2 seconds to run, really) consider also functionalizing the contents of the loop. Later on if you want to split the loop across cores or machines it will help you tremendously.
 - The best way to parallelize is to avoid doing so at every opportunity. Often many computations can be sped up through _vectorization_, i.e. using arrays in numpy and other libraries to perform math rather than python native objects like lists.

But even if you haven't done any of these steps, it's still completely doable to split up code across cores or machines. It will just take a bit more work sometimes.

# Step 0: Optimizing your code

Donald Knuth once said that "premature optimization is the root of all evil." He wasn't wrong, but when you have a script that takes many minutes (or hours) to run optimization is no longer premature. How can you optimize your code to reduce wasted time?

## Vectorization

The first and easiest step is **vectorization** of mathematical operations. A good but silly example is a dot product of two matrices. Suppose we have two matrices that we want to perform the dot product of:

```python
import numpy as np
import time

A = np.random.randn(1000, 1000)
B = np.random.randn(1000, 1000)
output = np.zeros((1000, 1000))

# Let's first do the silly thing
tic = time.process_time()
for i in range(1000):
    for j in range(1000):
        elemout = 0
        for elem in range(1000):
            elemout += A[i, elem] * B[elem, j]
        output[i, j] = elemout
toc = time.process_time()
print(f"For loop multiplication took {toc - tic:0.1f} s")

# Now lets try the smart thing
ntic = time.process_time()
arroutput = A @ B  # the @ operator is python shorthand for np.dot(A, B)
ntoc = time.process_time()
print("vectorized operation took {ntoc-ntic:0.1f} s")
```

This returns a pretty remarkable speedup:

```
For loop multiplication took 236.70352599999998s
vectorized operation took 152.5ms
```

This means that the vectorized operation is 1500x faster! Why is this?

Many factors affect the result (look up the Python global interpreter lock, or GIL, for the other huge reason) but one major speedup occurs because Numpy in this example is effectively performing _hidden parallelization_ of the array operation.

Numpy's back-end code is primarily written in C, a low-level and highly performant language. It takes advantage of many features of modern CPUs intended to speed up array operations (or more generally, Single Instruction Multiple Data (SIMD) operations to perform the same operation on many numbers). The Numpy code for array multiplication is written in C and compiled, so once you tell it to multiply two very large arrays the operation is quickly and efficiently spread across all CPU cores.

Admittedly this is a toy example that really shows a huge improvement, but with some thought even more complicated tasks can be vectorized efficiently. Even some that already use Numpy! If we want to compute the mean pixel intensity for each pixel across several hundred 1000x1000 images, we could write a for loop to do so. However we could speed things up drastically by simply _stacking the images along a new dimension_, making a 3-D array of 2-D images. Then we simply average across the new dimension.

```python
images = []
for i in range(100):
    image = np.random.randn(1000, 1000)
    images.append(image)

# The slow way: For each element i and j, take the mean
def pixavg(images, i, j):
    pixvals = [image[i, j] for image in images]
    return sum(pixvals) / len(pixvals)

averages = np.zeros((1000, 1000))
tic = time.process_time()
for i in range(image.shape[0]):
    for j in range(image.shape[1]):
        averages[i, j] = pixavg(images, i, j)
toc = time.process_time()
print(f"Serial averaging took {toc - tic:0.3f} seconds")

# The fast way: stacking
# np.stack concatenates arrays along a new axis, which becomes the new first dimension
# The shape of the stacked array will be (100, 1000, 1000), i.e. (N_images x X_pix x Y_pix)
vecimages = np.stack(images)
tic = time.process_time()
vecaverages = np.mean(vecimages, axis=0)
toc = time.process_time()
print(f"Vectorized evaluation took {toc - tic:0.3f} seconds")
```

Yielding a speed of 9.808 seconds for the for loop and 0.035 seconds for the numpy computation.

## Pre-compilation (Optional)

Supposing we have done all we could to vectorize our operations in code, the next step for a slow and difficult function is to try **pre-compilation** of the section of code that is very slow.

Python is an _interpreted_ programming language: This means that each line of python is executed separately from the others, in sequence, by the language. When a line runs it is translated into CPU instructions on-the-fly, executed, and when done the next line is passed to the process.

Other languages are often _compiled_, meaning that the entire script or program is processed ahead of time. The whole program is processed into bytecode (the CPU instructions) all at once, taking into account what future and past steps are doing, and then passed in one big set of instructions.

In practice this means that while interpreted languages are very easy to work with for scripting, testing, on-the-fly analysis, and interactive developing they are not as efficient or as fast as compiled languages. The interpreter loop (Read --> evaluate --> print --> loop back) introduces a lot of overhead communication. If you want to go as fast as possible this can often be a bottleneck, especially when you have a complicated function with many steps that must be applied over and over again.

Python's beauty is that the ecosystem often address problems like this with useful packages. In this case one such excellent package is [**Numba**](https://numba.pydata.org/), which allows for python numpy code to be **pre-compiled** before being executed many many times.

While Numba does have [quite a few restrictions on what kind of code can be pre-compiled](https://numba.readthedocs.io/en/stable/reference/pysupported.html#pysupported), and requires that the compiled function must take objects of a fixed type that can be inferred, it can yield enormous speed-ups. Numba also supports automatic parallelization of for loops, and for very, very advanced users (or less advanced users who have masochistic tendencies) can also be used to compile custom kernels for CUDA GPUs.

Pre-compilation is a difficult process, and requires understanding on a lower level how Python and the data you work with in Numpy operated, but it can yield great gains for custom math applied thousands of times.

# Step 1: Using many CPUs

So it's come to this: You need to split your code up, whether because it cannot be easily vectorized or is just too heavy to run alone, to run in parallel on many CPUs on your machine. The good news is: splitting across cores is easy! 

A good preparation to this step is to run your code and look at the task manager/activity monitor/`htop` output for your machine. What does the CPU utilization look like? Is it a single core at 100% all of the time? Or is it a sawtooth function of 100% --> 5% --> 100%? Or possibly, is it already using all the cores, all the time? (How to read `htop`, and how not to take over the shared workstation: [Sharing the workstation](https://github.com/neurolingo-lab/lab-wiki/wiki/Accessing-lab-workstation(s)-remotely#sharing-the-workstation-htop-nice-and-talking-to-each-other).)

In the first two cases using CPU parallelization will yield a speed up. In the latter case, you're honestly at a point where you need to skip this step and go straight to multi-machine computation (clusters, cloud compute, etc).

There are several libraries for parallelization on single machines in python. I will cover some of them here to see what options are available, but **if you're in a hurry and just want to know what I recommend**, use **`joblib` for local-only parallel work**, and use **Dask if you need to be able to communicate between processes**.

## `multiprocessing` module

By default python ships with the `multiprocessing` module, which can create a pool of workers (cores) to which function evaluations can be assigned. Let's take a look at this first:

```python
import multiprocessing
import numpy as np
import time

# If you're running an interactive interpreter, this is necessary to get the child processes to inherit the function
# 'my_slow_function'. In a script it's not necessary. The "fork" method of spawning isn't supported at all on Windows.
multiprocessing.set_start_method("fork")

A = np.random.randn(200)

def my_slow_function(x):
    time.sleep(1)
    return x @ x

# Single-process implementation first
tic = time.time()
for i in range(5):
    _ = my_slow_function(A)
toc = time.time()
print(f"Serial evaluation took {toc - tic:0.2f} s")

# Generate a pool of workers
tic = time.time()
pool = multiprocessing.Pool(processes=5)
results = pool.map(my_slow_function, [A]*5)
toc = time.time()
print(f"Serial evaluation took {toc - tic:0.2f} s")
```

results in what we might expect:
```
Serial evaluation took 5.02 s
Serial evaluation took 1.05 s
```

Since we evaluated all function calls in parallel over 5 processes, it took 1/5 the time plus a little extra for the overhead of generating new processes.

## `joblib` module

The `multiprocessing` module can be annoying for several reasons in practice. It is sensitive to the system it is being used on, for example, and several functionalities are not available in Windows. It is also fragile for use in the interpreter (ipython as well, basically any "command line style" interaction with python) and cannot use functions defined there.

The Joblib module is a powerful tool that extends the functionality of `multiprocessing` and uses the idea of _pipelines_ in how it's implemented. The core idea is that you generate a set of objects called "futures", which represent the outcome of a given computation. Futures are objects which initially are just placeholders, and once they are passed through the pipeline to compute become results.

Let's take a look at how futures work:
```python
from joblib import delayed
import numpy as np
import time

@delayed # This is a "wrapper" in python, equivalent to defining the function, then redefining it as delayed(my_func).
def my_func(x):
    time.sleep(1)
    return x @ x

A = np.random.randn(100, 100)

tic = time.time()
futures = [my_func(A)]*5
toc = time.time()
print(f"Generated future in {1000*(toc-tic):0.3f} ms")
print(futures[0])
```

This results in a time of ~0.05ms. The futures took far less time to generate than we would expect from a function call. This is because it is simply a placeholder. When we look at a future, it contains only the function and the data input to the function. In order to get the outcome, we need to perform the computation using the `Parallel` class:

```python
from joblib import Parallel

tic = time.time()
Parallel(n_jobs=5)(futures)
toc = time.time()
print(f"Execution took {toc-tic:0.3f} s")
```

Actually executing the futures, across 5 processes or "jobs", takes about 1.170s. Notice that this is a little slower than `multiprocessing`, because of additional overhead from the joblib library to make it less painful to run things in parallel. The above can be compressed into a single line for convenience:

```python
def my_func(x):
    time.sleep(1)
    return x @ x

Parallel(n_jobs=5)(delayed(my_func)([A]*5))
```

## Dask

Dask is something of a heavy hitter, but allows for incredibly powerful techniques to make large-scale parallel computation doable, especially for tasks requiring many steps that communicate with one another.

Dask is a many-in-one framework for dealing with big data and big computation. It provides methods of dealing with Pandas-style dataframes that are larger than memory (up to many TB in size), methods to parallelize computation locally, and even methods to parallelize across multiple machines. I will only talk about the `dask.delayed` and `dask.distributed` modules here, but others exist.

Writing parallel code in Dask is less simple than `joblib` or `multiprocessing`, but has the advantage of only requiring a few changes to scale from a single computer all the way to hundreds of nodes on the cluster. The added complexity and overhead can be well worthwhile if you plan on expanding later.

Dask uses the same concept of **futures** as `joblib`, which is to say placeholders for future computation. The way these placeholders work is a bit different than `joblib` however. 

```python
import dask
from dask.distributed import LocalCluster
import numpy as np
import time

@dask.delayed  # This functions similarly to the joblib delayed decorator, but returns a "dask.Future" object
# instead of a tuple containing (function, arguments) when evaluated
def matmult(X, Y):
    time.sleep(1)
    return X @ Y

@dask.delayed
def elemsq(X):
    time.sleep(1)
    return X ** 2

A = np.random.randn(100, 100)
B = np.random.randn(100, 100)

# Let's first take a look at how the futures work. We will first multiply A and B, then do the element-wise square of the result
C = matmult(A, B)
print(C)  # We can get the intermediate future C for the matrix mult
D = elemsq(C)
print(D)  # or the final future for the chaining

tic = time.time()
print(D.compute())
toc = time.time()
print(f"Took {toc - tic:0.2f} s to compute")
```

Now instead of using something else (like in `joblib`) to compute the result, we can just call the `.compute()` method on the future, and it will run the computation and spit out the result. This takes the expected amount of time of 2 seconds.

If we want to parallelize across futures objects, we need to create a "cluster" of workers. This cluster in the below example is just a set of worker processes on your computer that each use a core. Later on we will see how you can easily change to each worker being a whole job on the compute cluster. Below is a diagram of how the system works, roughly, and then some example code:

```mermaid
flowchart TD
    subgraph Cluster
        w1[Worker 1]
        w2[Worker 2]
        w3[Worker 3]
        w4[worker 4]
        w5[Worker 5]
    end
    Client -->|compute| Cluster
    Cluster -->|gather| Client
```

```python
from dask.distributed import Client, LocalCluster

futures = []
for i in range(10):
   futures.append(elemsq(matmult(A, B)))

cluster = LocalCluster()  # A cluster that automatically uses all of your machine's CPUs
client = cluster.get_client()  # The client lets us interact with the cluster

tic = time.time()
computed_futures = client.compute(futures)
toc = time.time()
print(f"Submitting futures took {toc - tic:0.4f} seconds")

tic = time.time()
results = client.gather(computed_futures)
toc = time.time()
print(f"Gathering results took {toc-tic:0.4f} seconds")
```

Which gives us:

```
Submitting futures took 0.0011 seconds
Gathering results took 2.0492 seconds
```

Notice, the time spent computing isn't where we would think, based on how the `.compute()` method worked on the individual futures! When you call `client.compute(futures)` it doesn't wait for the computation to finish to return a result. Instead, what it does it parcel out the tasks to each of our workers. **`client.compute()` does not block!** It's just task submission, and the script can go ahead before the tasks are done

`client.gather()` then collects the results once they're read **blocking the script from continuing until everything is done.** This is why this step takes the time we would expect, the 2 seconds.

**The power of Dask is that the `LocalCluster` can be replaced by many other interfaces, such as a SLURM cluster or even AWS instances. All you would need to do is swap that line out.**

