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
### Lab Report Task #1
For Item #1 of the lab activity, do the following: 

| Version | D refs | D1 misses | D1 miss rate | Checksum |
| --- | ---: | ---: | ---: | --- |
| `ijk` | | | | |
| `ikj` | | | | |
| `blocked` | | | | |

1. Report which matrix multiplication version had the fewest misses by filling up the table above.
2. For each version or implementation of the matrix multiplication, explain in detail how spatial locality and temporal locality affected these numbers. Use the access pattern for matrix `B` to explain your result. 

## Checkpoint Task 2 (20 points) : Understanding `transpose_basic()`
Still using the smoketest python notebook you used earlier, do the following steps:
1. Download the [image-transposition starter code (lab8-image-transpose.c)](https://drive.google.com/file/d/1Xw7xC5TNHHNctiyK-Pl11ZdWoSkblVHm/view?usp=sharing), [earth.ppm](https://drive.google.com/file/d/1Hutf9BppnbJftHOeHA3Ky_T4VbgV1Ah2/view?usp=sharing), and [4k.ppm](https://drive.google.com/file/d/1av1wli3Bzay_-aAgJWF__Q_INA7iunHW/view?usp=sharing). Upload them to your Google Colab's **Files** pane to the notebook's working directory.
2. Open `lab8-image-transpose.c` and locate `transpose_basic` and `transpose_improved` function. Observe that in the line `.lab8 earth.ppm 0` in the code below, the `0` corresponds to the `mode` variable used in the `main` function of the C code (refer to the last `if-else` block of code in the `main` function). Mode `0` calls `transpose_basic`; mode `1` calls `transpose_improved`.
3. In a new code cell in your colab notebook, copy, paste and run the following code in a new cell:

```bash
%%bash
set -e
gcc -O2 -g lab8-image-transpose.c -o lab8
./lab8 earth.ppm 0
mv output.ppm earth.mode0.ppm
```
This code compiles the `lab8-image-transpose.c`code in mode `0` (so that it calls the `transpose_basic` function). The program generates the `earh.mode0.ppm`. 

4. To display and view the output, copy, paste and run the code below on a new code cell in your colab notebook:

```python
from PIL import Image
import matplotlib.pyplot as plt

fig, axes = plt.subplots(1, 2, figsize=(9, 4))
for ax, filename in zip(axes, ("earth.ppm", "earth.mode0.ppm")):
    with Image.open(filename) as image:
        width, height = image.size
        image.thumbnail((400, 400))
        ax.imshow(image)
        ax.set_title(f"{filename} ({width} × {height})")
        ax.axis("off")
plt.show()
```

#### Understanding he RGB byte offsets in the `transpose_basic()` for-loop
Each pixel of the input PPM image uses three consecutive bytes, one byte for  each color channel: **red, green, and blue**. The outer loop, `for (uint32_t rgb = 0; rgb < 3; rgb++)`, processes one color channel at a time. The values `0`, `1`, and `2` select red, green, and blue, respectively.

| Buffer | Pixel index | Byte offset of the selected channel |
| --- | --- | --- |
| Input `data` | `r * width + c` | `(r * width + c) * 3 + rgb` |
| Output `temp` | `c * height + r` | `(c * height + r) * 3 + rgb` |

Multiplying the pixel index by `3` gives the byte offset of that pixel's red channel. Adding `rgb` selects the byte to copy. For example, pixel index `2` starts at byte `6`, so its RGB bytes have offsets `6`, `7`, and `8`.

After transposition, input row `r` and column `c` become output row `c` and column `r`. The output width is the original `height`, which explains why the output pixel index uses `c * height + r`. The same `rgb` value on both sides preserves the channel being copied.

#### Generating the Cachegrind Report
In a new cell, copy, paste and run the following code:

This code generates the cache access report;`tee` displays the reports both in your Colab notebook and saves them to file named `earth.mode0.txt`. 

```bash
%%bash
set -euo pipefail

valgrind --tool=cachegrind --cache-sim=yes \
    --I1=32768,8,64 --D1=32768,8,64 --LL=33554432,16,64 \
    --cachegrind-out-file=earth.mode0.cgout \
    ./lab8 earth.ppm 0 2>&1 | tee earth.mode0.txt
```

### Lab Report Task #2 
Observe the two images generated and their dimensions and write your observations in your lab report. Briefly describe the order or pattern by which the basic transpose function access each pixel of the image. Does it access the imgae pixels by row? or by column?  Does it do a blocking technique similar to the DGEMM algorithm for matrix multiplication? If yes, how so? If not, explain the memory access caveats and performance of this basic image transpose implementation, support your answer using the Cachegrind report. Add a table that summarizes the `D refs`, `D1 misses`, and `D1 miss rate` of the `transpose_basic()` function.

## Checkpoint Task 3 (50 points) : Implementation of `transpose_improved()`
1. Write your own improved transpose code function inside the empty `transpose_improved` function in `lab8-image-transpose.c`. Do not change the `transpose_basic()` for comparison. Remember, your function must generate the same exact transposed version as that of the generated image of `transpose_basic()`.

!!! tip "Hint"

    Use spatial and temporal locality to reduce cache misses. You can process adjacent RGB bytes together or try processing rectangular tiles. 

2. To test your code and compare it to the original transpose function, copy, paste and run the following code in a new cell in your Google Colab notebook:

```bash
%%bash
set -euo pipefail
gcc -O2 -g lab8-image-transpose.c -o lab8

for image in earth 4k; do
    for mode in 0 1; do
        valgrind --tool=cachegrind --cache-sim=yes \
            --I1=32768,8,64 --D1=32768,8,64 --LL=33554432,16,64 \
            --cachegrind-out-file="$image.mode$mode.cgout" \
            ./lab8 "$image.ppm" "$mode" 2>&1 | tee "$image.mode$mode.txt"
        mv output.ppm "$image.mode$mode.ppm"
    done
    cmp "$image.mode0.ppm" "$image.mode1.ppm"
    echo "$image outputs match."
done
```

This code runs the cachegrind simulation using the same cache settings for applying each of the two modes `0` and `1` on the `earth.ppm` image and the `4k.ppm` image. 

`cmp` is used to verify that the improved function generates the same transposed image as that of the basic transpose function. 

Your implementation of the improved verion, Mode `1`, must achieve a **combined L1 data miss rate of at most 4%**. 

!!! important "Important"

    Artificially inflating the hit rate by unnecessarily accessing memory locations **will not not be accepted** as valid improvements of reducing the miss rate.

### Lab Report Task #3
In your lab report, describe the technique you used to realize the improved version of the image transposition. How exactly did you use spatial and temporal locality to reduce cache misses? Did you process adjacent RGB bytes together or did you use a tiling technique? Describe your approach in full detail. You may use illustrations to help your explanation.

Show that your improved version reduces the cache miss by filling in the values in the table below:

| Input | Version | D refs | D1 misses | D1 miss rate | Outputs match? |
| --- | --- | ---: | ---: | ---: | --- |
| `earth.ppm` | Baseline | | | | |
| `earth.ppm` | Improved | | | | |
| `4k.ppm` | Baseline | | | | |
| `4k.ppm` | Improved | | | | |

Paste a screenshot of the original `earth.ppm` and `4k.ppm` images as well the their transposed versions using the `transpose_basic()` and `transpose_improved()` functions.

## Submission Details

Submit the following files through Google Classroom:

1. Edited C code (rename the file as `lastname_lab8.c`). This is originally the `lab8-image-transpose.c` with your implemetation of the `transpose_improved()` function included.

2. Lab Report saved as `lastname_lab8_report.pdf` containing your complete outputs to Lab Report Task #1, Lab Report Task #2, and Lab Report Task #3.

**Deadline: December 11, 11:59PM, via Google Classroom**