# Project 4

## CUDA iota Implementation

This project implements a CUDA version of the `std::iota` function and compares its performance against a CPU implementation.

The CPU version initializes each element in a vector sequentially:

```cpp
values[i] = i + startValue;
```

The CUDA version performs the same operation in parallel using GPU threads. Each thread computes one element of the vector using its thread index.

---

## CPU Timing Results

|Vector<br>Length|Wall Clock<br>Time|User Time|System Time|
|:--:|--:|--:|--:|
|10| 0.00| 0.00| 0.00|
|100| 0.00| 0.00| 0.00|
|1000| 0.00| 0.00| 0.00|
|10000| 0.00| 0.00| 0.00|
|100000| 0.00| 0.00| 0.00|
|1000000| 0.00| 0.00| 0.00|
|5000000| 0.02| 0.00| 0.02|
|100000000| 0.56| 0.08| 0.47|
|500000000| 2.80| 0.43| 2.36|
|1000000000| 5.87| 0.97| 4.89|
|5000000000|39.39| 7.38|32.00|

---

## GPU Timing Results

|Vector<br>Length|Wall Clock<br>Time|User Time|System Time|
|:--:|--:|--:|--:|
|10| 0.34| 0.01| 0.31|
|100| 0.26| 0.00| 0.24|
|1000| 0.25| 0.01| 0.22|
|10000| 0.25| 0.01| 0.23|
|100000| 0.25| 0.01| 0.22|
|1000000| 0.26| 0.01| 0.23|
|5000000| 0.29| 0.02| 0.25|
|100000000| 0.87| 0.15| 0.69|
|500000000| 3.37| 0.75| 2.60|
|1000000000| 6.46| 1.44| 5.00|
|5000000000|38.90| 9.13|29.75|

---

## Performance Discussion

The CUDA implementation did not significantly outperform the CPU implementation for the iota problem. For smaller vector sizes, the GPU version was slower because launching GPU kernels and transferring memory introduces overhead.

Even for larger vector sizes, the GPU and CPU runtimes were relatively similar. This happens because the iota operation is very simple and mostly memory-bound, meaning there is very little computation per element. Since GPUs perform best on highly parallel computational workloads, CUDA is not an ideal solution for this specific task.

---

## Julia Set CUDA Implementation

The second part of the project involved converting a CPU-based Julia/Mandelbrot set generator into a CUDA implementation.

The CUDA kernel computes one image pixel per GPU thread. Each thread repeatedly evaluates a complex-number equation until the value escapes a threshold or reaches the maximum number of iterations. The iteration count is then converted into a color value and written into the output image.

The program generates a fractal image in PPM format using GPU acceleration.

---

## Generated Fractal Image
![Julia Set](julia.ppm)
