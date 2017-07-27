### Download Eclipse offline version
http://www.eclipse.org/downloads/eclipse-packages/

### Top 16 Java Utility Classes 
[Read this](http://www.programcreek.com/2015/12/top-10-java-utility-classes/).

### [Read this](http://www.know.bi/blog/article) for the Weka plugins for PDI (Pentaho Data Integration): Scoring and Forecasting

### LD_LIBRARY_PATH and Eclipse
```
use Eclipse to set environment variable LD_LIBRARY_PATH.
You do it from the "Run..." or "Debug..." dialog, in the "Environment" tab.

Example:
Name: LD_LIBRARY_PATH
Value: /home/choojun/Downloads/dist_linux_x86_64/
```

### Threads and available processors
```
int numberOfThreads_ = Runtime.getRuntime().availableProcessors() ;
```

### GPU Programming and Java
Be aware of the fact that CUDA/OpenCL will not automagically make computations faster. GPU programming is an art, and it can be very, very challenging to get it right. It is worth in noting that GPUs are well-suited only for certain kinds of computations.

**Note 1**: You may compute anything on the GPU. However, whether you will achieve a good speedup or not is an issue. It is due to a problem of 'task parallel' or 'data parallel'. Task parallel refers to problems where several threads are working on their own tasks, more or less independently. Data parallel refers to problems where many threads are all doing the same - but on different parts of the data. Note that the latter is the kind of problem that GPUs are good at: They have many cores, and all the cores do the same, but operate on different parts of the input data. 

**Note 2**: "Simple math but with huge amount of data": it sound like a perfectly data-parallel problem and thus like it was well-suited for a GPU. It is no doubts and agreed that GPUs are ridiculously fast in terms of theoretical computational power (FLOPS, Floating Point Operations Per Second). However, they are often throttled down by the memory bandwidth which are categorised into memory bound and compute bound.

Memory bound refers to problems where the number of instructions that are done for each data element is low. For example, consider a parallel vector addition: You'll have to read two data elements, then perform a single addition, and then write the sum into the result vector. You will not see a speedup when doing this on the GPU, because the single addition does not compensate for the efforts of reading/writing the memory.

Compute bound refers to problems where the number of instructions is high compared to the number of memory reads/writes. For example, consider a matrix multiplication: The number of instructions will be O(n^3) when n is the size of the matrix. In this case, one can expect that the GPU will outperform a CPU at a certain matrix size. Another example could be when many complex trigonometric computations (sine/cosine etc) are performed on "few" data elements. 

**Note 3**: Suppose that reading/writing one data element from the "main" GPU memory has a latency of about 500 instructions....
GPUs is data locality: always kept as close as possible to the GPU cores. GPUs have certain memory areas, i.e. referred to as "local memory" or "shared memory", that usually is only a few KB in size, but particularly efficient for data that is about to be involved in a computation.

Threads in Java, with all the concurrency infrastructure, give the impression that we just have to split work and distribute it among several processors. On the other hand, GPU programming is an art. We encounter challenges on a much lower level with GPU programming Occupancy, register pressure, shared memory pressure, memory coalescing ... just to name a few CUDA examples over here :D 

In summary, when you have a data-parallel, compute-bound problem to solve, the GPU is the way to go. 


