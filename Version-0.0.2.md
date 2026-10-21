# Version 0.0.2

**Status:** released on 2026-10-21 — [GitHub release](https://github.com/YadeWira/PArc/releases/tag/v0.0.2).

Patch release for CLI feedback while testing large files.

## Changes

- `a`, `u`, `f`, `d`: after the created/updated summary, print **ratio, elapsed time and throughput**.
- `t`, `x`, `e`: append **elapsed time and throughput** to the existing summary line.
- Large single-file archives now show why they take longer (Tornado/REP path).

Example:

```text
Created data.parc (parc): 1 file(s) and 0 director(ies), 1876746240 bytes -> 1083919516 bytes
  ratio: 57.76%   time: 11.64 s   speed: 153.7 MB/s
```

## Artifacts

| file | SHA-256 |
|---|---|
| `parc-0.0.2-linux-x86_64` | `87223c49373e9c7c0761fece0621fc88d47460d79be3941cee21fb625cdcbda3` |
| `parc-0.0.2-win64.exe` | `56c5e46e714b64e38690f093abffc722bd20b89cd32a9ec16c6c12f893014398` |
| `parc-0.0.2-win32.exe` | `e48060f8874dd55590616b95db424a0b236b6c90bc449ae4a0719e7370b08fa6` |

The Tornado/REP speed optimization for very large single files is the next engineering item.
