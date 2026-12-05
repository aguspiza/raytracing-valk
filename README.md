# raytracing-valk

Ray tracing in a weekend in [Valk](https://valk-lang.dev/), ported from
[raytracing-c](https://github.com/aguspiza/raytracing-c). It writes the same
`ray.tga`, byte for byte, as the C, Nim, Goose and Bend ports.

Written blind, without a local Valk compiler. GitHub Actions installs Valk,
builds, checks the sha256 of `ray.tga` (`test.sh`) and benchmarks against C on
the same runner (`bench.sh`). The first build compiled and matched both hashes.

```
valk build main.valk --release --cpu native -o ray
./ray [samples] [--threads n]
./test.sh     # ray.tga byte-identical at 1 spp / 1 thread and 4 spp / all threads
./bench.sh    # against ../raytracing-c, on this machine
```

## Same image as C

Everything is `f32`, operation by operation as in `main.c`. `valk.math` only has
`f64` functions, so `sqrtf`, `tanf` and `powf` are declared `extern` and come from
libm, as in C. Valk does not fuse multiply-adds, so no `-ffp-contract=off` is
needed.

## Layout

- **Scene**: a `class` of flat `Array[f32]` (centers, `r * r`, radius, albedo,
  parameter) and the camera, built on the main thread and handed to the threads
  as an `atomic Scene`, a read-only view.
- **Hit test**: one pass over the spheres, the same arithmetic per sphere as
  the C port's two passes (which only exist so gcc vectorizes the first).
- **Threads**: one worker per CPU. Each takes a plain copy of the scene
  (`clone`), so the hot loop does not read through the atomic view, then takes
  rows one at a time from a shared counter, like OpenMP's
  `schedule(dynamic, 1)`. Pixels go into an `atomic Array[u8]`.
- **No `unsafe`**: the point is to measure Valk as it is meant to be written,
  not C in Valk syntax.

## Timing

GitHub Actions `ubuntu-latest` (AMD EPYC 9V45, 4 threads), Valk 0.10.6
`--release --cpu native`, against raytracing-c with gcc `-O3 -march=native
-fopenmp` built and run on the same runner. Median of 3 runs. Runners differ
between workflow runs (C took 1.81 s in one and 2.23 s in the other), so compare
each Valk time with the C time beside it.

Two versions, both without `unsafe` and both writing the same `ray.tga`:

- **Scalar** (`main`): the same algorithm written the same way as the other ports.
- **SIMD** (branch [`simd`](../../tree/simd)): the first pass of the hit test
  written by hand with `f32x8` vectors, 8 spheres at a time.

| Run               | C       | Valk scalar | ratio | C       | Valk SIMD | ratio |
| ----------------- | ------- | ----------- | ----- | ------- | --------- | ----- |
| 4 spp, 1 thread   | 1.81 s  | 5.24 s      | 2.9×  | 2.23 s  | 3.50 s    | 1.6×  |
| 4 spp, 4 threads  | 0.70 s  | 2.49 s      | 3.6×  | 0.89 s  | 1.66 s    | 1.9×  |
| 64 spp, 4 threads | 10.95 s | 39.22 s     | 3.6×  | 14.16 s | 25.64 s   | 1.8×  |
| Peak RAM          | 6.3–6.5 MB | 7.1–7.6 MB |    | 6.3–6.7 MB | 7.1–7.4 MB |  |
| Binary, stripped  | 22 KB   | 231 KB      |       | 22 KB   | 232 KB    |       |

### Why the scalar version is 3 times slower

The disassembly of the hit test (the `ir` job in CI dumps Valk's IR and the
machine code of an optimized build) shows a scalar loop that, for every sphere,
checks the index against the length of each of the four arrays and reloads
their data pointers, because those checks keep LLVM from moving the loads out
of the loop. C, Nim and Goose use the same two-pass layout so that gcc
vectorizes the first pass by itself with AVX, 8 spheres per instruction; Valk's
compiler does not vectorize it. `sqrtf` is not the cost: it compiles to
`vsqrtss`, with a libm call only for negative inputs.

Two other suspects changed nothing when taken out: reading the scene through
the `atomic` view in the hot loop, and zeroing two 2 KB arrays on every hit test.

### What the SIMD branch shows

Writing by hand what gcc does by itself for the other ports halves the gap, to
about 1.6× on one thread. It is not the comparison the other ports make, which
is why `main` stays scalar. The remaining gap is likely the bounds checks in the
second pass and in the color loop; not measured.

### Valk's own benchmarks

Valk's site shows it 2 to 5 times faster than Rust. Those benchmarks use no
SIMD; they mostly measure allocation (binary-tree, where Rust's version makes
one `Box` per node instead of using an arena) and standard-library code (JSON,
LRU). The one purely numeric benchmark there, spectral-norm, is a tie between
Valk, Go and Rust.

The same repository also has benchmarks of data shared between four threads
(`shared-read`, `shared-channel`, `shared-lock`, `shared-cache`,
`shared-broadcast`), in the
[README of `examples/bench`](https://github.com/valk-lang/valk/blob/main/examples/bench/README.md)
rather than on the site. There Valk is slower than Go in all five, by 1.8 to
2.9 times (Valk 0.7.11): 0.83 s against 0.35 s in `shared-read`, 0.35 s against
0.12 s in `shared-broadcast`.
