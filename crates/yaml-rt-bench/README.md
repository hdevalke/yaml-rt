# yaml-rt-bench

[![CI](https://github.com/hdevalke/yaml-rt/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/hdevalke/yaml-rt/actions/workflows/ci.yml)

Parse-only benchmarks for yaml-rt, Saphyr 0.5.0, and Rapid YAML 0.16.0. yaml-rt
retains source, trivia, CST nodes, and semantic metadata for round-trip editing.
This unpublished workspace crate requires Rust 1.96 or newer.

## Run the comparison

From the workspace root, initialize the Rapid YAML submodule and run both baselines.
The Rapid YAML build requires a C++11 compiler.

```sh
git submodule update --init third_party/rapidyaml
cargo bench -p yaml-rt-bench --features baselines --bench parse
```

Use `--features saphyr-baseline` to run the Rust-only comparison or
`--features rapidyaml-baseline` to run only the Rapid YAML variants. The arena
variant includes copying the immutable input into Rapid YAML's tree. Criterion
prepares the mutable buffer for the in-place variant before timing begins.

For performance gates, run Criterion three times with default sampling and take
the median of the run medians. Use Rapid YAML's arena variant for the `parse_large`
comparison. `parse_scaling` uses fixed-width flat mappings, and `parse_phases`
measures source construction, CST construction, and full-document parsing.

Past results and optimization notes are in [Benchmark history](HISTORY.md).

## Library comparison (2026-12-28)

The core from `4406ec4` was measured against Saphyr 0.5.0 and Rapid YAML
0.16.0 on an AC-powered Intel Core i5-8250U. The build used Rust 1.101.0
with `-C target-cpu=native`, GCC 15.3.0 for the C++ shim and Rapid YAML, and
Criterion 0.8.2. Each cell is the median of [three run medians](comparison-2026-12-28.csv).
Lower times are better.

Each run used CPU 3, 50 samples, a one-second warm-up and a two-second
measurement target per case. The filter selects all 15 distinct inputs shared
by the four modes. It takes flat mappings from `parse_scaling` and skips the
duplicates in `parse_large`.

```sh
filter='^(parse|parse_scaling|parse_hotpaths)/|^parse_large/[^/]+/(mixed|shallow|wide)'
for run in 1 2 3; do
  taskset -c 3 cargo bench --locked -p yaml-rt-bench --features baselines \
    --bench parse -- "$filter" --sample-size 50 --warm-up-time 1 \
    --measurement-time 2 --noplot --save-baseline "run$run"
done
```

| Fixture | yaml-rt (µs) | Saphyr (µs) | Rapid YAML arena (µs) | Rapid YAML in-place (µs) |
| --- | ---: | ---: | ---: | ---: |
| Small config | 2.07 | 4.03 | 1.05 | 1.07 |
| Medium nested | 8.88 | 18.44 | 3.26 | 3.32 |
| Block scalars | 1.81 | 3.37 | 1.04 | 1.06 |
| Multi-document | 3.67 | 6.81 | 1.69 | 1.78 |
| Flat mapping, 100 entries | 17.44 | 97.99 | 17.90 | 18.08 |
| Flat mapping, 1,000 entries | 167.44 | 984.47 | 179.24 | 172.45 |
| Flat mapping, 5,000 entries | 863.27 | 4,865.95 | 926.19 | 1,104.33 |
| Mixed block/flow, 1,000 items | 2,970.57 | 7,272.76 | 1,491.35 | 1,462.90 |
| Shallow flow, 128 entries | 97.87 | 296.58 | 47.31 | 47.46 |
| Wide flow sequence, 1,024 items | 139.32 | 368.56 | 77.00 | 76.30 |
| Quoted scalars, 256 entries | 253.27 | 639.37 | 93.24 | 93.33 |
| Block scalars, 128 entries | 162.07 | 330.67 | 75.21 | 78.04 |
| Nested configuration, 128 entries | 221.52 | 736.71 | 121.09 | 118.68 |
| JSON objects, 256 entries | 229.18 | 872.83 | 96.98 | 96.67 |
| Mixed flow, 256 entries | 407.96 | 1,061.59 | 170.52 | 166.33 |

Across all 15 inputs, yaml-rt took **65.5% less time than Saphyr** by
geometric mean and had a lower median on every input. It took **1.82×**
Rapid YAML arena's time and **1.79×** Rapid YAML in-place's time. Each
fixture has equal weight in these ratios.

yaml-rt had the lowest median on the three flat mappings, taking 5.3% less
time than Rapid YAML arena and 9.9% less than Rapid YAML in-place by
geometric mean. The smaller differences are within the observed variation
between runs. Rapid YAML led on the remaining 12 inputs. The largest relative
gap was on medium nested YAML, where yaml-rt took 2.73× the arena time.

The [November comparison](HISTORY.md#library-comparison-2026-11-22) used
different Rust and Saphyr versions. Changes between the two tables reflect
the full build and measurement environment.

## Profile yaml-rt

Measure allocations, total allocated bytes, peak live bytes, and retained bytes
with `profile_alloc`. Its positional arguments are entry count, iteration count,
and mode. `full` retains a `YamlDoc` and `cst` retains the source and CST.
`--shape` accepts `flat`, `mixed-flow`, `flow`, `quoted`, `block`, or `json`.
`--file PATH` takes an input file followed by iteration count and mode.

```sh
cargo bench -p yaml-rt-bench --bench profile_alloc -- 1000 100 full
cargo bench -p yaml-rt-bench --bench profile_alloc -- --shape mixed-flow 1000 100 cst
cargo bench -p yaml-rt-bench --bench profile_alloc -- \
  --file third_party/rapidyaml/bm/cases/travis.yml 100 full
```

`profile_parse` parses the non-error YAML Test Suite inputs separately by
default. `--mode stream` combines the fixtures into one stream. Build with
`--no-run` to profile the executable with Linux `perf`.

```sh
cargo bench -p yaml-rt-bench --bench profile_parse -- --repeat 1 --mode cases
cargo bench -p yaml-rt-bench --bench profile_parse --no-run
perf record -g -- PATH_TO_PROFILE_PARSE --repeat 1000 --mode cases
perf report
```

## Rapid YAML native harness

The CMake adapter registers yaml-rt as `bm_ryml_yamlrt_arena` in Rapid YAML's
Google Benchmark executable. It times the immutable-input `YamlDoc::parse`
call and document destruction. The harness requires CMake, Python, a C++
compiler, and Rapid YAML's benchmark dependencies. Build it from the workspace
root.

```sh
cmake -S crates/yaml-rt-bench/rapidyaml -B target/rapidyaml-bm -DCMAKE_BUILD_TYPE=Release
cmake --build target/rapidyaml-bm --config Release --target ryml-bm-parse
cmake --build target/rapidyaml-bm --config Release --target ryml-bm-parse-travis
cmake --build target/rapidyaml-bm --config Release --target ryml-bm-parse-all
```

Results are under `target/rapidyaml-bm/rapidyaml/bm/bm-results`. To generate a
plot, configure CMake with a Python environment that has the plotting packages.

```sh
uv venv target/rapidyaml-bm/plot-venv
uv pip install --python target/rapidyaml-bm/plot-venv/bin/python \
  -r third_party/rapidyaml/proj/c4proj/bm-xp/requirements.txt
cmake -S crates/yaml-rt-bench/rapidyaml -B target/rapidyaml-bm \
  -DPython_EXECUTABLE="$PWD/target/rapidyaml-bm/plot-venv/bin/python"
cmake --build target/rapidyaml-bm --config Release --target ryml-bm-parse-travis-plot
```

To profile the yaml-rt variant on one fixture, filter the executable by its
benchmark name. Keep captures in a local build directory or `/tmp`.

```sh
perf record -g -- target/rapidyaml-bm/rapidyaml/bm/ryml-bm-parse-0.16.0 \
  '--benchmark_filter=bm_ryml_yamlrt_arena$' --benchmark_min_time=3s \
  third_party/rapidyaml/bm/cases/travis.yml OUTPUT_FILE /tmp/yaml-rt-benchmark.json
```

Licensed under either [Apache-2.0](https://github.com/hdevalke/yaml-rt/blob/main/LICENSE-APACHE)
or [MIT](https://github.com/hdevalke/yaml-rt/blob/main/LICENSE-MIT), at your option.
