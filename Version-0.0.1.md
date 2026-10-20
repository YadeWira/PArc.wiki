# Versión 0.0.1

**Estado:** candidata de lanzamiento. La etapa de pruebas terminó; falta la aprobación para crear el tag y publicar el release.

## Cambios principales

- Formato propio **`.parc`**; se eliminó la lectura/escritura de `.arc` y la GUI.
- Recuperación **Reed–Solomon** (`parc-rs1`); se eliminó el XOR de `.arc`.
- Volúmenes, cifrado autenticado, stdin/stdout, enlaces y rutas largas.
- Códecs en Pascal: LZMA, PPMd, GRZip, Dict, LZP, Tornado, REP, Delta, MM/TTA, BCJ, DisPack, SREP y LZ4.
- Presets `-m1`…`-mx` ajustados para quedar **más chicos y más rápidos** que FreeArc 0.67.1 (ver [[Benchmarks]]).
- Se eliminó la **creación de SFX** (`-sfx`, `parcsfx`). Los SFX viejos se siguen leyendo y actualizando conservando su módulo.
- `-fmt` ya no existe; PArc solo escribe `.parc`.

## Plataformas y pruebas

- **Linux x64**: CLI (35 casos), stdin/stdout, volúmenes, recuperación RS, cifrado, DisPack (12), SREP (27), BCJ (12), Tornado, vectores criptográficos (3.403), correcciones (FAT32/enlaces/disco lleno), LZMA (48/48 y 63/63) y fuzz (100 iteraciones, 0 crashes).
- **Windows 10 x64**: binario win64 y binario win32 en WOW64; crear/listar/verificar/extraer, `u`/`f`/`d`, cifrado, `-rr`, volúmenes y nombres UTF-8.
- **Windows 7 SP1 x64**: binarios de 32 y 64 bits, incluyendo un archivo creado en Linux y viceversa.
- **SREP win32**: verificado con el binario de 32 bits y un archivo cruzado a Linux.
- Ida y vuelta `.parc` Linux ↔ Windows con `diff` byte a byte.

## Artefactos preparados

| archivo | SHA-256 |
|---|---|
| `parc-0.0.1-linux-x86_64` | `f05a31758d3ed7be40a351dcc18d692c42e26818cc87612bfc67bd95f6d87a44` |
| `parc-0.0.1-win64.exe` | `80cf2da53b3088a6b5bc5f7af943da3b1471a4f022e38722bc03c187c1e5a664` |
| `parc-0.0.1-win32.exe` | `5b3fab35ac8edb8855bb722a30c1470af453eaad9f11fe50662fa73c1f7fb089` |

Se publican como adjuntos del release al aprobar el lanzamiento. También se pueden compilar con:

```sh
./build.sh linux64
./build.sh win64
./build.sh win32
```

## Limitaciones conocidas

Ver [[Limitaciones-y-FAQ]].
