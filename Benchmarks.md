# Benchmarks

Comparison against **FreeArc 0.67.1** using its built-in presets (`arc.exe -cfg-`), via `tests/bench_vs_freearc.sh`. FreeArc is only a performance oracle; PArc does not read or write `.arc`. Both use **4 compression threads** (`PARC_THREADS=4`, `Arc.exe -mt4`); times are the best of two runs.

Test corpora (5–43 MB): C headers from `/usr/include`, Python sources, `.so` binaries, a mixed set and 3,000 small files. Total original size: 89.2 MB.

## Size

Delta of total archive size (PArc − FreeArc; negative = PArc smaller):

| level | text | binaries | mixed | 3,000 small files |
|---|---|---|---|---|
| `-m1` | −14.0% | −10.2% | −9.7% | −17.8% |
| `-m2` | −3.9% | −13.5% | −9.1% | −10.2% |
| `-m3` | −2.9% | −7.4% | −5.0% | −4.8% |
| `-m4` | −3.4% | −2.8% | −2.3% | −4.2% |
| `-m5` | −1.3% | −0.9% | −0.9% | −0.5% |
| `-m6`…`-m9` | −1.0% | −0.2% | −0.3% | −0.3% |
| `-mx` (fast decode) | −1.0% | −0.2% | −0.4% | −0.3% |
| `-mxx` (CM) | −16.1% | −8.2% | −8.2% | −7.5% |

Aggregate ratio (compressed / original; lower is better): `-m6` 20.98%, `-mx` 20.98%, `-mxx` 19.15%; FreeArc `-mx` 21.06%.

## Speed

Wall-clock time on the 44 MB mixed corpus (FreeArc includes Wine startup):

| level | PArc | FreeArc | | level | PArc | FreeArc |
|---|---|---|---|---|---|---|
| `-m1` | 0.99 s | 1.68 s | | `-m6` | 6.28 s | 10.28 s |
| `-m2` | 1.39 s | 2.44 s | | `-m7` | 6.06 s | 10.32 s |
| `-m3` | 2.93 s | 3.97 s | | `-m8` | 5.80 s | 10.29 s |
| `-m4` | 4.10 s | 6.21 s | | `-m9` | 5.93 s | 10.60 s |
| `-m5` | 4.03 s | 8.60 s | | `-mx` (fast) | 5.62 s | 10.48 s |

`-mxx` on the same corpus takes ~30 s.

Decoding (verification `t`) on the mixed corpus: `-m6` 2.3 s, `-mx` 2.3 s, `-mxx` 31.6 s. Moving from CM to PPMd/LZMA made `-mx` about 12× faster to decode while still beating FreeArc in size; `-mxx` keeps the old CM ratio for when decode time does not matter.

Across the four corpora PArc is smaller in **40 of 40** level×corpus pairs up to `-mx` and faster in **38 of 40**. The two speed exceptions are `-m1` and `-m3` on binaries (0.94 s vs 0.59 s and 2.86 s vs 2.61 s); both still compress 10.2% and 7.4% smaller. In `-m1`…`-m9` the typical speed advantage is 1.4–2.2× with 0.2–13.5% smaller archives. Independent blocks are compressed and verified in parallel.

## Reproduce

```sh
ARC_EXE=/path/to/Arc.exe bash tests/bench_vs_freearc.sh some-directory
```

Numbers come from one machine and two runs per level; use them to compare methodology, not as an absolute guarantee.
