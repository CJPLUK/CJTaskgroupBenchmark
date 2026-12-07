# CJTaskgroupBenchmark

Benchmark workspace for comparing Cangjie's `threadScope` against the raw
`spawn`/`Future.get()` primitive. A matching Swift structured-concurrency suite
is retained as a separate cross-language reference.

The Cangjie suite compares both APIs across:

- fixed-work CPU scaling;
- trivial-task scheduling cost;
- a skewed pipeline that highlights completion-order result processing; and
- mixed service-style latency with downstream CPU work.

The CPU and scheduling cases are direct overhead comparisons. The pipeline and
mixed-latency cases also show the difference between `threadScope`'s
completion-order iterator and collecting spawned futures in submission order.

## Layout

```text
.
|- minimal-benchmark/
|- results/
|- src/
|- swift-benchmark/
`- tools/
```

## Run The Minimal Cangjie Comparison

The standalone minimal suite compares uniform CPU work, increasing CPU work
(lightest tasks submitted first), decreasing CPU work (heaviest tasks submitted
first), base and heavy skewed pipelines with downstream processing, and
trivial-task scheduling.
It alternates measurement order between `threadScope` and `spawn` to reduce
ordering bias.

The uniform, increasing/decreasing skew, and base pipeline cases use exactly
20 million iterations across 1, 2, 4, 8, 16, or 32 tasks. The increasing/decreasing
skew cases allocate work with linear weights `1…N`, rounding cumulative allocations
to preserve the total, and reverse the same tasks for decreasing work. Earlier
tasks tend to finish first in the increasing case and last in the
decreasing case; actual completion order depends on scheduling. Result collection
only computes a checksum, with no downstream CPU processing.

The `pipeline_skew_overlap` case splits its 20 million iterations into 12 million
producer iterations and 8 million serial downstream iterations. With multiple
tasks, the first producer does 10 million iterations and the remaining producers
share 2 million; each result triggers an equal share of downstream work. With one
task, that producer does all 12 million iterations, providing a control with no
possible overlap. Both APIs perform identical work and produce matching checksums.
Completion-order iteration lets `threadScope` process light results while the
straggler runs; submission-order `Future.get()` delays processing until it finishes.
This demonstrates a benefit of the provided completion-order API; a custom
completion queue built on `spawn` could also provide that overlap.

The separate `pipeline_skew_overlap_heavy` case scales every stage by 10, for
200 million iterations total: 100 million for the slow producer, 20 million
shared across light producers, and 80 million in serial downstream processing.
The one-task control performs 120 million producer iterations plus 80 million
downstream iterations. It uses the same task counts, warmups, alternating order,
and 15 measured samples as the base case.

```powershell
cd minimal-benchmark
cjpm run
```

Or write its CSV output to `results/cangjie-minimal-benchmark.csv`:

```powershell
bash tools/run_minimal_cangjie_benchmark.sh
```

Summarize the result with:

```powershell
python tools/compare_benchmarks.py results/cangjie-minimal-benchmark.csv
```

See [benchmark-results.ipynb](benchmark-results.ipynb) for a dependency-free
presentation and analysis of the recorded minimal benchmark results.

## Run The Cangjie Benchmark

The benchmark requires a Cangjie 1.1 toolchain with `std.concurrent` available.

```powershell
. ./path/to/cangjie/build-tools/envsetup.ps1
cjpm run
```

To mirror the main-repo CI gate, run:

```powershell
bash tools/run_cangjie_benchmark.sh
```

## Run The Swift Benchmark

```powershell
cd swift-benchmark
swift run
```

Or use the helper script:

```powershell
bash tools/run_swift_benchmark.sh
```

## Compare CSV Results

```powershell
python tools/compare_benchmarks.py results/cangjie-structured-benchmark.csv results/swift-structured-benchmark.csv
```

The report includes a dedicated within-Cangjie `threadScope` versus `spawn`
comparison and keeps the Swift comparison separate.
# internal-wiki
