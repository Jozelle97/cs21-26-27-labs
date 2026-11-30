
### A. Run and observe the baseline on earth.ppm

1. Download the [C starter](lab8-image-transpose.c), [earth.ppm](https://drive.google.com/file/d/1Hutf9BppnbJftHOeHA3Ky_T4VbgV1Ah2/view?usp=sharing), and [4k.ppm](https://drive.google.com/file/d/1av1wli3Bzay_-aAgJWF__Q_INA7iunHW/view?usp=sharing). Upload all three through Colab's **Files** pane to the notebook's working directory.
2. Open `lab8-image-transpose.c` and find `transpose_basic` and `transpose_improved`. Leave the baseline as supplied. Mode `0` calls `transpose_basic`; mode `1` calls `transpose_improved`.
3. In a new code cell, compile the starter and run mode `0`. The program writes `output.ppm`. Rename it so you can keep this baseline image.

```bash
%%bash
set -e
gcc -O2 -g lab8-image-transpose.c -o lab8
./lab8 earth.ppm 0
mv output.ppm earth.mode0.ppm
```

4. Add a **Python** code cell and run the following to view both images. Predict where the original left edge will appear in the output, then check your prediction. Record both images' dimensions and describe what happened to the left edge.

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

A transpose moves each pixel from input `(row, column)` to output `(column, row)` and swaps the dimensions. The original left edge becomes the output's top edge. In `transpose_basic`, the inner loop reads down an input column and writes across an output row. Swapping the loops would make the reads contiguous and spread out the writes. Consider how working on a small tile could help you use nearby pixels in both buffers before moving on.

### B. Print and save the baseline Cachegrind report

Run this in another Colab code cell. Cachegrind prints its summary to standard error. The `2>&1` sends it to the same stream as the program's output, and `tee` displays both in Colab and saves them to `earth.mode0.txt`.

```bash
%%bash
set -euo pipefail
valgrind --tool=cachegrind --cache-sim=yes \
    --I1=32768,8,64 --D1=32768,8,64 --LL=33554432,16,64 \
    --cachegrind-out-file=earth.mode0.cgout \
    ./lab8 earth.ppm 0 2>&1 | tee earth.mode0.txt
mv output.ppm earth.mode0.ppm
```

For Lab 8, record only the combined **`D refs`**, **`D1 misses`**, and **`D1 miss rate`**. Use the values before the parentheses. To print just those lines from the saved report, run this in a new cell.

```bash
%%bash
grep -E 'D refs:|D1 +misses:|D1 +miss rate:' earth.mode0.txt
```

### C. Implement and test an improved transpose

1. Implement `transpose_improved` in `lab8-image-transpose.c`. Preserve the output of the baseline and the same asymptotic running time, **O(width × height)**. Keep the baseline code available for comparison.
2. Use spatial and temporal locality to reduce cache misses. You can process adjacent RGB bytes together or try processing rectangular tiles. If you use tiles, handle partial tiles along the right and bottom edges.
3. Recompile with `-O2 -g` and profile modes `0` and `1` on both assigned images, using the same cache settings. Mode `1` must achieve a **combined L1 data miss rate of at most 4%**. Added accesses that artificially inflate the hit rate do not count toward the target.
4. Use `cmp` to verify that each improved output matches its baseline byte for byte. The following cell runs all four measurements, saves their reports, and checks the images.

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

| Input | Version | D refs | D1 misses | D1 miss rate | Outputs match? |
| --- | --- | ---: | ---: | ---: | --- |
| `earth.ppm` | Baseline | | | | |
| `earth.ppm` | Improved | | | | |
| `4k.ppm` | Baseline | | | | |
| `4k.ppm` | Improved | | | | |

Submit your edited C file, the completed table, and a short explanation of how your changes improve locality. Use the absolute D1 miss counts to show whether the improved version reduced the number of misses.