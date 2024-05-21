# Using multiple cores and multiple machines

The best way to approach parallelization of tasks in Python is to code with parallel processing in mind from scratch:
 - Functionalize everything that can reasonably be functionalized. If you use a 2 or more lines of code more than two or three times (even across your entire project) it often can benefit from being a function. This makes it easier down the line to write new scripts as well.
 - If you need to use for loops to accomplish anything computationally intensive (if it takes the loop more than 1-2 seconds to run, really) consider also functionalizing the contents of the loop (if it's more than one line). Later on if you want to split the loop across cores or machines it will help you tremendously.
 - The best way to parallelize is to avoid doing so at every opportunity. Often many computations can be sped up through _vectorization_, i.e. using arrays in numpy and other libraries to perform math rather than python native objects like lists.

But even if you haven't done any of these steps, it's still completely doable to split up code across cores or machines. It will just take a bit more work sometimes.

# Step 0: Optimizing your code

Donald Knuth once said that "premature optimization is the root of all evil." He wasn't wrong, but when you have a script that takes many minutes (or hours) to run optimization is no longer premature. How can you optimize your code to reduced wasted time?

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
arroutput = A @ B
ntoc = time.process_time()
print("vectorized operation took {ntoc-ntic:0.1f} s")
```

This returns a pretty remarkable speedup:

```
For loop multiplication took 236.70352599999998s
vectorized operation took 152.5ms
```

This means that the vectorized operation is 1500x faster! Why is this?

In brief it is because of several reasons (many having to do with the guts of the operating system and python). However one reason is relevant to our discussion: What Numpy does in this example is effectively _hidden parallelization_ of the array operation.

Numpy's back-end code is primarily written in C, a low-level and highly performant language. It takes advantage of many features of modern CPUs intended to speed up array operations (or more generally, Single Instruction Multiple Data (SIMD) instructions to the CPU to perform the same operation on many numbers). The Numpy code for array multiplication is written in C and compiled, so once you tell it to multiply two very large arrays the operation is quickly and efficiently spread across all CPU cores.

Admittedly this is a toy example that really shows a huge improvement, but with some thought even more complicated tasks can be vectorized efficiently. Even some that already use Numpy! If we want to compute the mean pixel intensity for each pixel across several hundred 1000x1000 images, we could write a for loop to do so. However we could speed things up drastically by simply _stacking the images along a new dimension_, making a 3-D array of 2-D images. Then we simply average across the new dimension.

## Pre-compilation

Supposing we have done all we could to vectorize our operations in code, the next step for a slow and difficult function is to try **pre-compilation** of the section of code that is very slow.

Python is an _interpreted_ programming language: This means that each line of python is executed separately from the others, in sequence, by the language. When a line runs it is translated into CPU instructions on-the-fly, executed, and when done the next line is passed to the process.

Other languages are often _compiled_, meaning that the entire script or program is processed ahead of time. The whole program is processed into bytecode (the CPU instructions) all at once, taking into account what future and past steps are doing, and then passed in one big set of instructions.

In practice this means that while interpreted languages are very easy to work with for scripting, testing, on-the-fly analysis, and interactive developing they are not as efficient or as fast as compiled languages. The interpreter loop (Read --> evaluate --> print --> loop back) introduces a lot of overhead communication. If you want to go as fast as possible this can often be a bottleneck, especially when you have a complicated function with many steps that must be applied over and over again.

Python's beauty is that the ecosystem often address problems like this with useful packages. In this case one such excellent package is [**Numba**](https://numba.pydata.org/), which allows for python numpy code to be **pre-compiled** before being executed many many times.

While Numba does have [quite a few restrictions on what kind of code can be pre-compiled](https://numba.readthedocs.io/en/stable/reference/pysupported.html#pysupported), and requires that the compiled function must take objects of a fixed type that can be inferred, it can yield enormous speed-ups. Numba also supports automatic parallelization of for loops, and for very, very advanced users (or less advanced users who have masochistic tendencies) can also be used to compile custom kernels for CUDA GPUs.

Pre-compilation is a difficult process, and requires understanding on a lower level how Python and the data you work with in Numpy operated, but it can yield great gains for custom math applied thousands of times.

# Step 1: Using many CPUs

So it's come to this: You need to split your code up, whether because it cannot be easily vectorized or is just too heavy to run alone, to run in parallel on many CPUs on your machine. The good news is: splitting across cores is easy! 

A good preparation to this step is to run your code and look at the task manager/activity monitor/`htop` output for your machine. What does the CPU utilization look like? Is it a single core at 100% all of the time? Or is it a sawtooth function of 100% --> 5% --> 100%? Or possibly, is it already using all the cores, all the time? 

In the first two cases using CPU parallelization will yield a speed up. In the latter case, you're honestly at a point where you need to skip this step and go straight to multi-machine computation (clusters, cloud compute, etc).

There are several libraries for parallelization on single machines in python. By default python ships with the `multiprocessing` module, which can create a pool of workers (cores) to which function evaluations can be assigned. Let's take a look at this first:

```python
import multiprocessing
import numpy as np
import time

A = np.random.randn(200)
B = np.random.randn(200)

def my_slow_function(x, y):
    time.sleep(1)
    return x @ y

# Single-process implementation first
tic = time.time()
for i in range(5):
    _ = my_slow_function(A, B)
toc = time.process_time()
print(f"Serial evaluation took {toc - tic:0.2f} s")

# Generate a pool of workers
pool = multiprocessing.Pool(processes=5)
tic = time.time()
results = pool.map(my_slow_func, [(A,B)]*5)
toc = time.time()
