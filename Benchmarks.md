# Benchmarks

Comparison against **FreeArc 0.67.1** using its built-in presets (`arc.exe -cfg-`), via `tests/bench_vs_freearc.sh`. FreeArc is only a performance oracle; PArc does not read or write `.arc`.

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
| `-m1` | 1.17 s | 2.03 s | | `-m6` | 9.40 s | 10.84 s |
| `-m2` | 1.96 s | 2.81 s | | `-m7` | 9.21 s | 10.75 s |
| `-m3` | 3.42 s | 4.16 s | | `-m8` | 9.30 s | 11.00 s |
| `-m4` | 4.93 s | 6.41 s | | `-m9` | 8.99 s | 10.81 s |
| `-m5` | 7.07 s | 8.74 s | | `-mx` (CM) | 58.2 s | 10.8 s |

Across all seven corpora PArc is also ahead or tied within noise at every level up to `-m9`. `-mx` trades speed for ratio: on the 20 MB text corpus it takes ~21 s vs ~4.4 s for FreeArc `-mx`, but produces 1.81 MB vs 2.16 MB. Size margins at `-m5`/`-m6` on the heterogeneous corpus are small (0.04–0.14%).

## Reproduce

```sh
ARC_EXE=/path/to/Arc.exe bash tests/bench_vs_freearc.sh some-directory
```

Numbers come from one machine and one run; use them to compare methodology, not as an absolute guarantee.
