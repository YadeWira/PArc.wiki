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
- Linux ↔ Windows `.parc` round-trips compared byte by byte with `diff`.

## Prepared artifacts

| file | SHA-256 |
|---|---|
| `parc-0.0.1-linux-x86_64` | `deab1bee1b0d65c6895a511928f5eba126ec185f5fcae1cd04389a93cd1ab4ce` |
| `parc-0.0.1-win64.exe` | `5b4d01ab51d51557ed22d505fe705acd52ce6ea8bd208fbc19faa964beb67eb4` |
| `parc-0.0.1-win32.exe` | `f255ecf4aa10cf57343ae1713d8519ae40562d05362c8173e7d56346aca8f678` |

They will be attached to the GitHub release once the launch is approved. They can also be built with:

```sh
./build.sh linux64
./build.sh win64
./build.sh win32
```

## Known limitations

See [Limitations and FAQ](Limitations-and-FAQ).
