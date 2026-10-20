# Versión 0.0.1

**Estado:** candidata de lanzamiento (en pruebas antes de publicar).

## Cambios principales

- Formato propio **`.parc`**; se eliminó la lectura/escritura de `.arc` y la GUI.
- Recuperación **Reed–Solomon** (`parc-rs1`); se eliminó el XOR de `.arc`.
- Volúmenes, cifrado autenticado, stdin/stdout, enlaces y rutas largas.
- Códecs en Pascal: LZMA, PPMd, GRZip, Dict, LZP, Tornado, REP, Delta, MM/TTA, BCJ, DisPack, SREP y LZ4.
- Presets `-m1`…`-mx` ajustados para quedar **más chicos y más rápidos** que FreeArc 0.67.1 (ver [[Benchmarks]]).
- Se eliminó la **creación de SFX** (`-sfx`, `parcsfx`). Los SFX viejos se siguen leyendo y actualizando conservando su módulo.
- `-fmt` ya no existe; PArc solo escribe `.parc`.

## Plataformas probadas

- Linux x64: suite completa (CLI, volúmenes, recuperación, cifrado, códecs, fuzz).
- Windows 10 x64: `parc.exe` (win64) y `parc.exe` de 32 bits en WOW64.
- Windows 7 SP1 x64: binarios de 32 y 64 bits.
- Ida y vuelta de archivos `.parc` entre Linux y Windows (incluidos nombres UTF-8).

## Artefactos

Los binarios y sus SHA-256 se publican al cerrar la etapa de pruebas. Mientras tanto, se compilan con:

```sh
./build.sh linux64
./build.sh win64
./build.sh win32
```

## Limitaciones conocidas

Ver [[Limitaciones-y-FAQ]].
