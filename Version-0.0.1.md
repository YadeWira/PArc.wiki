# Version 0.0.1

**Status:** release candidate. Testing is complete; the tag and release await approval.

## Highlights

- Own **`.parc`** format; `.arc` reading/writing and the GUI were removed.
- **Reed–Solomon** recovery (`parc-rs1`); the `.arc` XOR scheme was removed.
- Volumes, authenticated encryption, stdin/stdout, symlinks and long paths.
- Codecs in Pascal: LZMA, PPMd, GRZip, Dict, LZP, Tornado, REP, Delta, MM/TTA, BCJ, DisPack, SREP and LZ4.
- `-m1`…`-m9` presets tuned to be **smaller and faster** than FreeArc 0.67.1; `-mx` uses a new context-mixing (`cm`) codec, 8–16% smaller on the test corpora at the cost of speed (see [Benchmarks](Benchmarks)).
- Independent blocks are compressed, verified and extracted in parallel; archive sizes and output bytes are unchanged.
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
| `parc-0.0.1-linux-x86_64` | `9d56207d2a5c0617e7397da44bedc49423d5a45a7a254ae6b6e01b0ad9da1c86` |
| `parc-0.0.1-win64.exe` | `e0d84cb7eac90ebea3dac83e04efb6e8c9304d9c41e5ba6a208adc446f3c69ae` |
| `parc-0.0.1-win32.exe` | `0432bfd64e3e1b12d7232d9418760c5f334ec9df5c62b09a6e9230bc47bf6dc8` |

They will be attached to the GitHub release once the launch is approved. They can also be built with:

```sh
./build.sh linux64
./build.sh win64
./build.sh win32
```

## Known limitations

See [Limitations and FAQ](Limitations-and-FAQ).
