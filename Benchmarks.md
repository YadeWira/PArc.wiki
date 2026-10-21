# Benchmarks

Comparison against **FreeArc 0.67.1** using its built-in presets (`arc.exe -cfg-`), via `tests/bench_vs_freearc.sh`. FreeArc is only a performance oracle; PArc does not read or write `.arc`. Both use **4 compression threads** (`PARC_THREADS=4`, `Arc.exe -mt4`); times are the best of two runs.

Test corpora (5–44 MB): C headers from `/usr/include`, Python sources, HTML documentation, `.so` binaries, a mixed set, a heterogeneous corpus and 3,000 small files.

## Size

Delta of total archive size (PArc − FreeArc; negative = PArc smaller):

| level | text | binaries | mixed | 3,000 small files |
|---|---|---|---|---|
| `-m1` | −13.1% to −16.2% | −10.2% | −9.7% | −17.8% |
| `-m2` | −3.0% to −6.1% | −1.5% | −1.6% | −9.7% |
| `-m3` | −2.2% to −7.7% | −1.2% | −1.2% | −4.6% |
| `-m4` | −3.4% to −8.0% | −2.8% | −2.3% | −4.2% |
| `-m5` | −0.6% to −1.3% | −0.9% | −0.6% | −0.5% |
| `-m6`…`-m9` | −0.3% to −0.7% | −0.2% | −0.3% | −0.3% |
| `-mx` (CM) | −9.2% to −16.1% | −8.2% | −8.2% | −7.5% |

## Speed

Wall-clock time on the 44 MB mixed corpus (FreeArc includes Wine startup):

| level | PArc | FreeArc | | level | PArc | FreeArc |
|---|---|---|---|---|---|---|
| `-m1` | 1.10 s | 1.68 s | | `-m6` | 6.08 s | 10.28 s |
| `-m2` | 1.67 s | 2.44 s | | `-m7` | 5.88 s | 10.32 s |
| `-m3` | 2.81 s | 3.97 s | | `-m8` | 6.01 s | 10.29 s |
| `-m4` | 4.21 s | 6.21 s | | `-m9` | 5.87 s | 10.60 s |
| `-m5` | 4.24 s | 8.60 s | | `-mx` (CM) | 33.05 s | 10.48 s |

Across four corpora (text, binaries, mixed, many small files; 89 MB total) PArc is smaller in **40 of 40** level×corpus pairs and faster in **35 of 40**. The exceptions are `-mx` on all four corpora and `-m1` on binaries (0.91 s vs 0.59 s, still 10.2% smaller). In `-m1`…`-m9` the typical speed advantage is 1.4–2.2× with 0.2–12.9% smaller archives. `-mx` is 7.5–16.1% smaller than FreeArc but 1.2–4.2× slower; against PArc's own `-m9` it saves 7–15% at 3.5–5.6× the time. Independent blocks are compressed and verified in parallel.

## Reproduce

```sh
ARC_EXE=/path/to/Arc.exe bash tests/bench_vs_freearc.sh some-directory
```

Numbers come from one machine and one run; use them to compare methodology, not as an absolute guarantee.
