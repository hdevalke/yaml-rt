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

The core from `4a274e3` was measured against Saphyr 0.5.0 and Rapid YAML
0.16.0 on an AC-powered Intel Core i5-8250U. The build used Rust 1.101.0
with `-C target-cpu=native`, GCC 15.3.0 for the C++ shim and Rapid YAML, and
Criterion 0.8.2. Each cell is the median of [three run medians](comparison-2026-12-28-4a274e3.csv).
Lower times are better.

Each run used CPU 3, 50 samples, a one-second warm-up and a two-second
measurement target per case. The filter selects all 15 distinct inputs shared
by the four modes in the historical comparison. It takes flat mappings from
`parse_scaling` and skips the duplicates in `parse_large`.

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
| Small config | 1.95 | 3.85 | 1.07 | 1.05 |
| Medium nested | 7.26 | 17.82 | 3.29 | 3.41 |
| Block scalars | 1.74 | 3.30 | 1.05 | 1.08 |
| Multi-document | 3.42 | 6.77 | 1.72 | 1.75 |
| Flat mapping, 100 entries | 18.16 | 96.04 | 18.25 | 17.97 |
| Flat mapping, 1,000 entries | 170.64 | 962.60 | 173.03 | 177.82 |
| Flat mapping, 5,000 entries | 852.55 | 4,877.07 | 917.55 | 1,100.72 |
| Mixed block/flow, 1,000 items | 2,666.55 | 7,297.30 | 1,451.92 | 1,458.50 |
| Shallow flow, 128 entries | 52.64 | 278.85 | 47.90 | 48.42 |
| Wide flow sequence, 1,024 items | 87.36 | 369.79 | 77.11 | 80.21 |
| Quoted scalars, 256 entries | 251.60 | 659.20 | 94.29 | 95.99 |
| Block scalars, 128 entries | 174.16 | 313.25 | 75.61 | 75.00 |
| Nested configuration, 128 entries | 212.79 | 733.17 | 120.16 | 118.81 |
| JSON objects, 256 entries | 135.65 | 900.91 | 96.37 | 96.94 |
| Mixed flow, 256 entries | 315.65 | 1,114.53 | 166.61 | 169.93 |

Across the 15 fixtures, yaml-rt took **70.1% less time than Saphyr** by
geometric mean and had a lower median on every input. It took **1.56×**
Rapid YAML arena's time and **1.53×** Rapid YAML in-place's time. Each
fixture has equal weight.

yaml-rt had the lowest median on the 1,000- and 5,000-entry flat mappings.
The three fastest modes were within 2% of each other at 100 entries.
Rapid YAML led on the other 12 inputs. The largest relative gap to the
arena parser was on quoted scalars, where yaml-rt took 2.67× as long.

Compared with the [earlier run on the same day](HISTORY.md#library-comparison-2026-12-28),
yaml-rt used **14.1% less time** by geometric mean. The largest reductions
were on shallow flow (46.2%), JSON objects (40.8%) and wide flow (37.3%).
The 128-entry block scalar fixture took 7.5% longer. These are separate
benchmark runs, so the timing changes cannot be attributed to individual
commits.

### Deep flow sequences

The following measurements use the same sampling settings in three separate
passes. To reproduce them, replace the filter above with
`^parse_flow/[^/]+/nested_flow_`. These inputs are excluded from the
15-fixture comparison. Saphyr 0.5.0 reports a recursion limit error at the
256th opening bracket.

| Levels | yaml-rt (µs) | Saphyr (µs) | Rapid YAML arena (µs) | Rapid YAML in-place (µs) |
| ---: | ---: | ---: | ---: | ---: |
| 32 | 3.72 | 13.84 | 2.88 | 3.02 |
| 256 | 20.17 | Unsupported | 22.02 | 22.30 |
| 1,024 | 73.84 | Unsupported | 96.11 | 95.22 |

At 1,024 levels, yaml-rt took 23.2% less time than Rapid YAML arena and
22.4% less than Rapid YAML in-place. Rapid YAML led at 32 levels.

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
