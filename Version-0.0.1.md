# Version 0.0.1

**Status:** release candidate. Testing is complete; the tag and release await approval.

## Highlights

- Own **`.parc`** format; `.arc` reading/writing and the GUI were removed.
- **Reed–Solomon** recovery (`parc-rs1`); the `.arc` XOR scheme was removed.
- Volumes, authenticated encryption, stdin/stdout, symlinks and long paths.
- Codecs in Pascal: LZMA, PPMd, GRZip, Dict, LZP, Tornado, REP, Delta, MM/TTA, BCJ, DisPack, SREP and LZ4.
- `-m1`…`-m9` presets tuned to be **smaller and faster** than FreeArc 0.67.1; `-mx` uses a new context-mixing (`cm`) codec, 8–16% smaller on the test corpora at the cost of speed (see [Benchmarks](Benchmarks)).
- **SFX creation removed** (`-sfx`, `parcsfx`). Existing SFX archives are still read and updated while preserving their stub.
- `-fmt` no longer exists; PArc only writes `.parc`.

## Platforms tested

- **Linux x64**: CLI (35 cases), stdin/stdout, volumes, RS recovery, encryption, DisPack (12), SREP (27), BCJ (12), Tornado, crypto vectors (3,403), fixes (FAT32/links/full disk), LZMA (48/48 and 63/63) and fuzz (100 iterations, 0 crashes).
- **Windows 10 x64**: 64-bit and 32-bit binaries under WOW64; create/list/test/extract, `u`/`f`/`d`, encryption, `-rr`, volumes and UTF-8 names.
- **Windows 7 SP1 x64**: 32-bit and 64-bit binaries, including archives created on Linux and vice versa.
- **SREP win32**: verified with the 32-bit binary and a cross-checked archive on Linux.
- **Context mixing (`cm`)**: round-trip verified on Linux, Windows 10 x64 and Windows 7 SP1 x64 with both 32- and 64-bit binaries; cross-checked archives on Linux.
- Linux ↔ Windows `.parc` round-trips compared byte by byte with `diff`.

## Prepared artifacts

| file | SHA-256 |
|---|---|
| `parc-0.0.1-linux-x86_64` | `27e33d00d7857faa4067816f71eaae5b7fcc15ca9ed3991ccf251b791b92ac3e` |
| `parc-0.0.1-win64.exe` | `d1510033c991a3852cdd8236eafc38e5dc2a001f1c186ad4aa21e195d5211c2f` |
| `parc-0.0.1-win32.exe` | `2b2846f09c8f946ab59eeeaed01fef8ceffe2729e362a73f48fc9e1a88cc62fc` |

They will be attached to the GitHub release once the launch is approved. They can also be built with:

```sh
./build.sh linux64
./build.sh win64
./build.sh win32
```

## Known limitations

See [Limitations and FAQ](Limitations-and-FAQ).
