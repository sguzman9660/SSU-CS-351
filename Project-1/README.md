## 1) Which program is fastest? Is it always the fastest?
**With debugging only (-g, no optimization)**

**200,000 blocks**

- malloc	0.070
- alloca	0.087
- new	0.248
- list	0.268

Without optimization, malloc.cpp was fastest.

### **With optimization (-O2 -g2)**
**200,000 blocks**

- alloca	0.030
- malloc	0.038
- new	0.048
- list	0.048

### **With aggressive optimization (-O3 -g2)**
**200,000 blocks**

- alloca	0.028
- malloc	0.039
- list	0.045
- new	0.047

The fastest program depends on the compiler optimization level.  
With debugging only (-g), malloc was fastest.  
With optimization (-O2 or -O3), alloca becomes the fastest.

## 2) Which program is slowest? Is it always the slowest?

From the results in the previous section:

- Without optimization (-g), list.cpp was the slowest.
- With optimization (-O2 or -O3), list.cpp and new.cpp were the slowest and had very similar runtimes.

In most cases, list.cpp is the slowest program, especially without optimization. However, it is not always strictly the slowest, since `new.cpp` often performs nearly the same when compiler optimizations are enabled.

## 3) Was there a trend in program execution time based on the size of data in each Node? If so, what, and why?

Yes, there was a clear trend.
As the size of data stored in each Node increased, the execution time increased for all programs.
For small node sizes (e.g., MIN_BYTES = 3, MAX_BYTES = 100), there was a noticeable performance difference between implementations. Allocation method played a significant role in runtime.
However, as node sizes increased (e.g., MIN_BYTES = 1024, MAX_BYTES = 4096), the runtimes of all programs became very similar.

When nodes are small, allocation overhead makes up a larger portion of runtime, so differences between implementations are more noticeable.

When nodes are large, most of the time is spent initializing and hashing the data, so allocation strategy matters less and runtimes become similar.

## 4) Was there a trend in program execution time based on the length of the block chain?

Yes.

As the number of blocks (`NUM_BLOCKS`) increased, execution time increased roughly linearly for all programs.
For small block counts (e.g., 10,000), runtimes were near zero.  
As the block count increased to 200,000, 1,000,000, and 5,000,000, execution time increased proportionally.
