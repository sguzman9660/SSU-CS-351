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

In most cases, list.cpp is the slowest program, especially without optimization. However, it is not always strictly the slowest, since new.cpp often performs nearly the same when compiler optimizations are enabled.

## 3) Was there a trend in program execution time based on the size of data in each Node? If so, what, and why?

Yes, there was a clear trend.
As the size of data stored in each Node increased, the execution time increased for all programs.
For small node sizes (e.g., MIN_BYTES = 3, MAX_BYTES = 100), there was a noticeable performance difference between implementations. Allocation method played a significant role in runtime.
However, as node sizes increased (e.g., MIN_BYTES = 1024, MAX_BYTES = 4096), the runtimes of all programs became very similar.

When nodes are small, allocation overhead makes up a larger portion of runtime, so differences between implementations are more noticeable.

When nodes are large, most of the time is spent initializing and hashing the data, so allocation strategy matters less and runtimes become similar.

## 4) Was there a trend in program execution time based on the length of the block chain?

Yes.

As the number of blocks (NUM_BLOCKS) increased, execution time increased roughly linearly for all programs.
For small block counts (e.g., 10,000), runtimes were near zero.  
As the block count increased to 200,000, 1,000,000, and 5,000,000, execution time increased proportionally.

## 5) Consider heap breaks, what’s noticeable? Does increasing the stack size affect the heap? Speculate on any similarities and differences in programs?

### What’s noticeable?

alloca.cpp has almost no increase in heap breaks as NUM_BLOCKS increases.  
The other programs (list, new, malloc) show more heap breaks as the number of blocks increases.

This happens because:
- alloca.cpp allocates Nodes on the stack.
- The others allocate Nodes on the heap.
- More heap allocations require more memory pages from the OS.

### Does increasing the stack size affect the heap?

No. Increasing the stack size only allows deeper recursion for alloca.cpp.  
The stack and heap are separate memory regions, so changing the stack size does not change heap usage.

### Similarities and differences

All programs build and hash a linked list, so they grow as the work increases.

The main difference is where memory is allocated:
- alloca.cpp → stack
- malloc, new, list → heap

## 6) Considering either the malloc.cpp or alloca.cpp versions of the program, generate a diagram showing two Nodes. Include in the diagram the relationship of the head, tail, and Node next pointers. show the size (in bytes) and structure of a Node that allocated six bytes of data, include the bytes pointer, and indicate using an arrow which byte in the allocated memory it points to.

### Linked List Structure
head

|

v

+-------------------+ +-------------------+

| Node A | -----> | Node B | -----> nullptr

+-------------------+ +-------------------+

^ ^

| |

tail (if B is last node) ---------+

### Node Structure (64-bit system example)

Each Node contains:

- next pointer (8 bytes)
- numBytes (size_t) (8 bytes)
- bytes pointer (8 bytes)

Total for Node structure itself: 24 bytes 
(does not include allocated data)

Node:

+-------------------------+

| next (Node*) 8 bytes|

+-------------------------+

| numBytes (size_t)8 bytes|

+-------------------------+

| bytes (uint8_t*) 8 bytes| ----+

+-------------------------+ |

v


### Allocated Data (6 bytes)

If this Node allocated 6 bytes of data:

Allocated memory (6 bytes):

+----+----+----+----+----+----+

| b0 | b1 | b2 | b3 | b4 | b5 |

+----+----+----+----+----+----+

^

|

bytes pointer points here (b0)

The `bytes` pointer stores the address of `b0`, the first byte of the allocated block.

## 7) There's an overhead to allocating memory, initializing it, and eventually processing (in our case, hashing it). For each program, were any of these tasks the same? Which one(s) were different?

### What was the same?

All programs:
- Created a linked list
- Allocated memory for data
- Initialized the data
- Traversed the list and hashed the bytes

The hashing and data processing work were the same in every version.

### What was different?

The main difference was how memory was allocated:

- alloca.cpp → stack allocation
- malloc.cpp → heap allocation using malloc
- new.cpp → heap allocation using new
- list.cpp → heap allocation managed by std::list

So the overhead differences come from the allocation method, not from hashing or initialization.

## 8) As the size of data in a Node increases, does the significance of allocating the node increase or decrease?

The significance of allocating the node decreases as the data size increases.
