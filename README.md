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
- **Hit test**: the two passes of the C port; `qbs` and `discs` are fixed
  `[f32 x 512]` arrays on the stack.
- **Threads**: `thread.parallel_for(H, ...)` hands out one row at a time, like
  OpenMP's `schedule(dynamic, 1)`. Each row writes its pixels into an
  `atomic Array[u8]` (every element store is an atomic store).

## Timing

GitHub Actions `ubuntu-latest` (AMD EPYC 9V45, 4 threads), Valk 0.10.6
`--release --cpu native`, against raytracing-c with gcc `-O3 -march=native
-fopenmp`. Median of 3 runs, same runner, one run of the workflow.

| Run                 | C wall | C RAM  | Valk wall | Valk RAM |
| ------------------- | ------ | ------ | --------- | -------- |
| 4 spp, 1 thread     | 1.60 s | 6.6 MB | 5.08 s    | 6.8 MB   |
| 4 spp, 4 threads    | 0.61 s | 6.4 MB | 2.45 s    | 7.0 MB   |
| 64 spp, 4 threads   | 9.75 s | 6.2 MB | 39.08 s   | 7.1 MB   |
| Binary, stripped    | 22 KB  |        | 230 KB    |          |

Valk is about 3.2 times slower than C on one thread and 4 times on four, with the
same RAM. The likely costs, not yet measured one by one: reads of the scene
through the `atomic` view in the hot loop, bounds checks on every array index,
zeroing two 2 KB arrays on every hit test, and an atomic store per pixel byte.
