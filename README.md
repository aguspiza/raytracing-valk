# raytracing-valk

Ray tracing in a weekend in [Valk](https://valk-lang.dev/), ported from
[raytracing-c](https://github.com/aguspiza/raytracing-c). The goal is the same
`ray.tga`, byte for byte, as the C, Nim, Goose and Bend ports, and a fair speed
comparison with C on the same machine.

Written blind (no local Valk compiler): GitHub Actions installs Valk, builds,
checks the sha256 of `ray.tga` (`test.sh`) and benchmarks against C (`bench.sh`).

```
valk build main.valk --release --cpu native -o ray
./ray [samples] [--threads n]
```
