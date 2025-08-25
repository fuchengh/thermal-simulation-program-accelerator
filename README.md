# Thermal Simulation Program Accelerator

## Results

![alt text](image-1.png)

- Ranked in the top 5 in the competition (Ivory)
- Achieved a 140x speedup compared to the naive implementation using 8 threads

## Approach

1. Implemented a thread pool
2. Utilized AVX instructions
3. Applied cache-oblivious optimization, reducing cache misses by 30%

## Code Implmentation

Check [stencil.cpp](stencil.cpp) for implmentation
