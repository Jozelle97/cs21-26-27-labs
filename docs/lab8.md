---
title: CS 21 26.1 Lab 8
---

<h2 align="center"> CS 21 26.1 Lab 8 </h2>
<h1 align="center"> Cache Performance Optimization </h1>

## Overview

In this laboratory activity, you will explore the use of caching and effect of spatial and temporal locality in different algorithms for matrix multiplication and image transposition.

The walkthrough example will teach you how to use cachegrind using matrix multiplication as a sample program. For the lab activity, you will be improving an image-transposition code and verifying that your improved version still creates generates the same transposed image. For this lab acitivity, simulations will be done in Google Collab, thus, no machine requirements are needed.

## Relevant Links

- [Google Colab](https://colab.research.google.com/)
- [Cachegrind manual](https://valgrind.org/docs/manual/cg-manual.html)
- [Colab setup test notebook](https://drive.google.com/file/d/1-DmPdDCeQCW5Oq_yQOj92YKJQt2JBZ1n/view?usp=sharing)
- [Matrix multiplication demo](https://drive.google.com/file/d/15fABbzD-10FW-SLpBNmzPUN1K_zJPsoc/view?usp=sharing)
- [Image-transposition starter code](https://drive.google.com/file/d/1Xw7xC5TNHHNctiyK-Pl11ZdWoSkblVHm/view?usp=sharing)
- [earth.ppm](https://drive.google.com/file/d/1Hutf9BppnbJftHOeHA3Ky_T4VbgV1Ah2/view?usp=sharing)
- [4k.ppm](https://drive.google.com/file/d/1av1wli3Bzay_-aAgJWF__Q_INA7iunHW/view?usp=sharing)

## General Instructions
For this lab activity, you will be submitting **one C code** and **a pdf file** containing lab report outputs/answers described in the Checkpoint Tasks below. The checkpoint tasks are due (TBA). This lab activity should be done **individually**.

## Preliminaries

### What is Valgrind Cachegrind?

Cachegrind is a tool that simulates cache memory and helps devlopers measure a program's reads, writes and cache misses at various cache levels. Cachegrind can also simulate how your program interacts with a machine's cache hierarchy and branch predictor. You can read more on Cachegrind in the [reference manual](https://valgrind.org/docs/manual/cg-manual.html).

A **cache hit** occurs when the requested cache line is already present in the cache. A **cache miss** occurs when the cache needs to fetch that line from the next level. A **hit** occurs when the requested line is already in the cache. A **miss** occurs when the line has to be fetched. In this lab, you will focus on **D1**, the simulated L1 data cache.

### Set up Google Colab

1. Sign in to Google Colab with your Google account. Download the [Colab setup test notebook](https://drive.google.com/file/d/1-DmPdDCeQCW5Oq_yQOj92YKJQt2JBZ1n/view?usp=sharing) and open it with **File → Upload notebook**.
2. Connect to a hosted **CPU** runtime and choose **Runtime → Run all**. The notebook installs GCC and Valgrind in the hosted runtime, generates a tiny PPM image, and profiles a baseline transpose using Cachegrind.
3. Check that the report includes **D1 misses** and **D1 miss rate**. The last cell should print `PASS: image dimensions and pixels match the expected transpose.`
4. Keep using this runtime. Download [lab8-matmul-demo.c](https://drive.google.com/file/d/15fABbzD-10FW-SLpBNmzPUN1K_zJPsoc/view?usp=sharing). In Colab, click the folder icon to open **Files**, then **upload the C file to the notebook's working directory**. Add new code cells below the setup test for the commands in this walkthrough.

!!! tip "Keep a copy of your work"

    Colab runtime files are temporary. Download your edited C file and reports before disconnecting. If your runtime resets, run the installation cell again and re-upload your files.

## Guided Walkthrough 

### A. Predict the access pattern in matrix multiplication

All three versions compute `C[i][j]` by summing `A[i][k] * B[k][j]` over `k`. C stores the matrices row by row. Each element is 4 bytes and each cache line is 64 bytes, so a line holds 16 adjacent elements of these aligned matrices.

| Loop order | First three reads from B | Byte distance between reads at N = 192 |
| --- | --- | ---: |
| `i → j → k` | `B[0][0]`, `B[1][0]`, `B[2][0]` | 768 |
| `i → k → j` | `B[0][0]`, `B[0][1]`, `B[0][2]` | 4 |

In `ijk`, the inner loop walks down a column of `B`, while `ikj` walks across a row. Predict which order uses more elements from each fetched line of `B`. This is **spatial locality**. Then trace `C[0][0]` in `ikj` at `k = 0` and `k = 1`. Revisiting the same element after one sweep of the output row is **temporal locality**.

Open `lab8-matmul-demo.c` and compare the three kernels. Each starts with a zeroed output matrix and uses the same update, `c[i][j] += a[i][k] * b[k][j]`. In `ijk`, the inner loop repeatedly updates one element of `C`. In `ikj`, the inner loop updates a row of `C`, then revisits it for the next value of `k`.

```c
/* ijk */
for (int i = 0; i < N; ++i) {
    for (int j = 0; j < N; ++j) {
        for (int k = 0; k < N; ++k) {
            c[i][j] += a[i][k] * b[k][j];
        }
    }
}

/* ikj */
for (int i = 0; i < N; ++i) {
    for (int k = 0; k < N; ++k) {
        for (int j = 0; j < N; ++j) {
            c[i][j] += a[i][k] * b[k][j];
        }
    }
}
```

The third version, `blocked`, uses the Double-Precision GEneral Matrix Multiplication (DGEMM) algorithm discussed in class. The outer loops select a tile from each matrix. The inner loops do the multiplication for that group of tiles.
 
```c
for (int ii = 0; ii < N; ii += BS) {
    int i_end = N - ii < BS ? N : ii + BS;
    for (int jj = 0; jj < N; jj += BS) {
        int j_end = N - jj < BS ? N : jj + BS;
        for (int kk = 0; kk < N; kk += BS) {
            int k_end = N - kk < BS ? N : kk + BS;
            for (int i = ii; i < i_end; ++i) {
                for (int j = jj; j < j_end; ++j) {
                    for (int k = kk; k < k_end; ++k) {
                        c[i][j] += a[i][k] * b[k][j];
                    }
                }
            }
        }
    }
}
```

The demo uses a block size `BS = 16`. For a full tile, the inner loops have the same bounds as in class. The end indices also handle partial tiles when `N` is not a multiple of `BS`. The innermost loop still walks down a column of `B`, but it visits only 16 rows before advancing to the next column in the tile. Predict how returning to those same cache lines sooner might affect the miss count.

### B. Generate the Cachegrind summary report

Add a code cell and run the following:

```bash
%%bash
set -e
gcc -std=c11 -O2 -g -fno-inline -fno-tree-vectorize \
    lab8-matmul-demo.c -o matmul

for order in ijk ikj blocked; do
    valgrind --tool=cachegrind --cache-sim=yes \
        --I1=32768,8,64 --D1=32768,8,64 --LL=33554432,16,64 \
        --cachegrind-out-file="matmul.$order.cgout" \
        ./matmul "$order"
done
```

### C. Reading the Summary Report

After running the code above, all three versions should print `N=192 checksum=10509699256711714662` and the Cachegrind summary. 

 The information seen in the cachegrind summary are interpreted as follows:

| Cachegrind line | What it measures | Example from the `ijk` run |
| --- | --- | ---: |
| `D refs` | Total data reads and writes | 14,536,996 |
| `D1 misses` | Data reads and writes that missed in the L1 data cache | 7,238,642 | 
| `D1 miss rate` | Percentage of data accesses that missed in L1 | 49.8% |
| `I refs` | Instruction fetches | 51,260,542 |
| `I1 misses` / `I1 miss rate` | Instruction fetches that missed in L1, and their percentage | 1,348 / 0.00% |
| `LLi misses` / `LLi miss rate` | Instruction fetches that missed at the last level, and their percentage of all instruction fetches | 1,320 / 0.00% |
| `LLd misses` / `LLd miss rate` | Data accesses that missed at the last level, and their percentage of all data accesses | 8,321 / 0.1% |
| `LL refs` | Instruction and data accesses that reached the last-level cache | 7,239,990 | |
| `LL misses` / `LL miss rate` | Last-level misses and their percentage of all original instruction and data accesses | 9,641 / 0.0% |

**For Lab 8, you only need three Cachegrind values from each run: `D refs`, `D1 misses`, and `D1 miss rate`.** Use the combined values shown before the read/write breakdown in parentheses. These counts cover the whole program, including initialization and the checksum.

In this example, `D1 miss rate = 100 × 7,238,642 ÷ 14,536,996 ≈ 49.8%`. The percentages in parentheses on the same line are the separate read and write miss rates. A displayed value of `0.00%` or `0.0%` can be a small nonzero rate rounded for display.

## Checkpoint Task 1 (30 points)
For Item #1 of the lab activity, do the following: 

| Version | D refs | D1 misses | D1 miss rate | Checksum |
| --- | ---: | ---: | ---: | --- |
| `ijk` | | | | |
| `ikj` | | | | |
| `blocked` | | | | |

1. Report which matrix multiplication version had the fewest misses by filling up the table above.
2. For each version or implementation of the matrix multiplication, explain in detail how spatial locality and temporal locality affected these numbers. Use the access pattern for matrix `B` to explain your result. 

## Checkpoint Task 2 (40 points) -- to follow

## Checkpoint Task 3 (30 points) -- to follow
