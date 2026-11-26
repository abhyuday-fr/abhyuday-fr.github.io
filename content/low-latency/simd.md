+++
date = '2026-11-26T11:43:14+05:30'
draft = false
comments = true
title = 'SIMD Vectorization in C++'
description = "Making CPUs process multiple values at once"
tags = ['cpp', 'simd', 'low-latency']
categories = ['Systems Programming', 'Low-Latency']
+++

SIMD allows a CPU to perform the same operation on multiple data elements simultaneously. Instead of processing four integers one at a time, the CPU may be able to add all four in a single vector instruction.

This is particularly useful in performance-critical applications such as image processing, game engines, scientific computing, signal processing, cryptography, numerical simulations, and high-performance systems.

## What is SIMD?

SIMD stands for Single Instruction, Multiple Data.

The idea is simple: a single instruction operates on multiple independent data elements stored inside a wider register.

So, instead of adding two integers at a time:

```bash
a0 + b0
a1 + b1
a2 + b2
a3 + b3
```

we pack the values into vectors registers and perform one vector addition:

```bash
⎡ a₀ ⎤     ⎡ b₀ ⎤     ⎡ a₀ + b₀ ⎤
⎢ a₁ ⎥  +  ⎢ b₁ ⎥  =  ⎢ a₁ + b₁ ⎥
⎢ a₂ ⎥     ⎢ b₂ ⎥     ⎢ a₂ + b₂ ⎥
⎣ a₃ ⎦     ⎣ b₃ ⎦     ⎣ a₃ + b₃ ⎦
```

The CPU doesn't necessarily need four separate addition instructions. It can use one vector addition instruction to perform all four additions simultaneously.

This is possible because modern CPUs have vector registers that are wider than ordinary scalar registers.

## Vector Registers

A traditional general-purpose register might hold a 32-bit integer. SIMD registers, however, can hold significantly more data. For example, a 256-bit AVX register can hold eight 32-bit floating-point values.

That means an instruction such as vector addition can operate on eight floats at once, assuming the operation and data are suitable for vectorization.

## SIMD vectorization in C++ using compiler auto-vectorization

The interesting part is that we don't always have to write SIMD instructions ourselves.

Modern C++ compilers such as GCC and Clang can automatically vectorize certain loops when they determine that it is safe and beneficial.

Let's take an example of array addition:

```cpp
void add_arrays(const float* a, const float* b, float *result, std::size_t n){
  for(std::size_t i = 0; i < n; i++){
    result[i] = a[i] + b[i];
  }
}
```

A compiler may transform the loop into something conceptually like:

```cpp
// Conceptual vectorized loop, not actual portable C++ syntax

for (std::size_t i = 0; i < n; i += 8)
{
    auto va = load_8_floats(&a[i]);
    auto vb = load_8_floats(&b[i]);

    auto vr = va + vb;

    store_8_floats(&result[i], vr);
}
```

Instead of processing one float per iteration, it processes eight.

The compiler can also generate a scalar remainder loop for the elements that don't fit into a complete vector.

### How to encourage auto-vectorization

Compile with optimization enabled:

```bash
g++ -O3 -march=native main.cpp -o simd_demo
```

- `-O3` enables aggressive optimization, including loop vectorization
- `-march=native` enables instruction sets supported by your current CPU


You can also ask GCC to report its vectorization decisions:

```bash
g++ -O3 -march=native -fopt-info-vec-optimized  main.cpp -o simd_demo
```

This is extremely useful when performance tuning because it lets you see whether the compiler actually vectorized your loops.

## Using SIMD instrinsics directly in C++

Auto-vectorization is convenient, but sometimes we want more control over what instructions are generated. In such cases, we can use SIMD intrinsics.

Intrinsics are compiler-provided functions that map closely to specific CPU instructions.

On x86, we can use Intel SSE or AVX intrinsics through headers such as:

```cpp
#include <immintrin.h>
```

Let's use it the array example:

```cpp
#include <immintrin.h>
#include <cstddef>

void add_arrays_avx(const float* a, const float* b, float* result, std::size_t n)
{
    std::size_t i = 0;

    for (; i + 8 <= n; i += 8)
    {
        __m256 va = _mm256_loadu_ps(&a[i]);
        __m256 vb = _mm256_loadu_ps(&b[i]);

        __m256 vr = _mm256_add_ps(va, vb);

        _mm256_storeu_ps(&result[i], vr);
    }

    // Handle remaining elements
    for (; i < n; ++i)
    {
        result[i] = a[i] + b[i];
    }
}
```

| Intrinsic | Purpose |
|-----------|---------|
| `_mm256_loadu_ps()` | Loads 8 floats into a 256-bit vector |
| `_mm256_add_ps()` | Adds 8 packed single-precision floats |
| `_mm256_storeu_ps()` | Stores 8 floats from a vector to memory |

The type `_m256` represents a 256-bit vector used with AVX.

compile it using:

```bash
g++ -O3 -mavx main.cpp -o avx_demo
```

**NOTE**: The CPU must support AVX, and the program must be built for an environment where those instructions are available. Executing unsupported instructions can cause an illegal-instruction exception.

Also, SIMD isn't only about addition but subtraction, multiplication, division, comparisons, bitwise operations, min/max and many more.

### A loop that is difficult to vectorize

```cpp
void prefix_sum(int *data, std::size_t n){
    for(std::size_t i = 1; i < n; i++){
        data[i] += data[i - 1];
    }
}
```

Here, each iteration depends on the previous iteration's result

This dependency makes straightforward SIMD vectorization difficult because the values cannot simply be calculated independently.

Other common obstacles include:
- Branch-heavy code.
- Irregular memory accesses.
- Pointer aliasing.
- Small datasets where vector setup and overhead outweigh benefits.
- Memory bandwidth limitations.

## Data Layout Matters

SIMD is much easier to use when data is organized in a way that allows efficient vector loads and stores.

See my post where I discussed about [Structure of Arrays](https://abhyuday-fr.github.io/low-latency/mem-footprint-redctn/)

## SIMD and modern C++ abstractions

Although intrinsics give us direct access to hardware-specific instructions, they also make our code less portable and harder to maintain.

For this reason, SIMD can also be approached through higher-level abstractions:
- Compiler auto-vectorization
- std::simd (standardized SIMD abstractions introduced in C++26)
- Libraries such as xsimd
- Architecture-specific intrinsics such as SSE, AVX, and NEON
The general idea is to express vector operations at a higher level, allowing implementations to map them to the appropriate hardware instruction set.

This becomes especially important when writing code that should run across different architectures, such as x86-64 and ARM64, without maintaining completely separate implementations.
