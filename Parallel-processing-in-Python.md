# Using multiple cores and multiple machines

The best way to approach parallelization of tasks in Python is to code with parallel processing in mind from scratch:
 - Functionalize everything that can reasonably be functionalized. If you use a 2 or more lines of code more than two or three times (even across your entire project) it often can benefit from being a function. This makes it easier down the line to write new scripts as well.
 - If you need to use for loops to accomplish anything computationally intensive (if it takes the loop more than 1-2 seconds to run, really) consider also functionalizing the contents of the loop (if it's more than one line). Later on if you want to split the loop across cores or machines it will help you tremendously.
 - The best way to parallelize is to avoid doing so at every opportunity. Often many computations can be sped up through _vectorization_, i.e. using arrays in numpy and other libraries to perform math rather than python native objects like lists.

But even if you haven't done any of these steps, it's still completely doable to split up code across cores or machines. It will just take a bit more work sometimes.

# Step 0: Optimizing your code

Donald Knuth once said that "premature optimization is the root of all evil." He wasn't wrong, but when you have a script that takes many minutes (or hours) to run optimization is no longer premature. How can you optimize your code to reduced wasted time?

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
