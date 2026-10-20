# Benchmarks

Comparación con **FreeArc 0.67.1** usando sus presets internos (`arc.exe -cfg-`), con `tests/bench_vs_freearc.sh`. FreeArc se usa solo como oráculo de rendimiento; PArc no lee ni escribe `.arc`.

Corpus de prueba (5–44 MB): cabeceras C de `/usr/include`, fuente Python, documentación HTML, binarios `.so`, mixto, corpus heterogéneo y 3.000 archivos chicos.

## Tamaño

Delta del tamaño total (PArc − FreeArc; negativo = PArc más chico):

| nivel | texto | binarios | mixto | 3.000 chicos |
|---|---|---|---|---|
| `-m1` | −13,1 % a −16,2 % | −10,2 % | −9,7 % | −17,8 % |
| `-m2` | −3,0 % a −6,1 % | −1,5 % | −1,6 % | −9,7 % |
| `-m3` | −2,2 % a −7,7 % | −1,2 % | −1,2 % | −4,6 % |
| `-m4` | −3,4 % a −8,0 % | −2,8 % | −2,3 % | −4,2 % |
| `-m5` | −0,6 % a −1,3 % | −0,9 % | −0,6 % | −0,5 % |
| `-m6`…`-mx` | −0,3 % a −0,7 % | −0,2 % | −0,3 % | −0,3 % |

## Velocidad

Tiempo de pared en el corpus mixto de 44 MB (FreeArc incluye el arranque de Wine):

| nivel | PArc | FreeArc | | nivel | PArc | FreeArc |
|---|---|---|---|---|---|---|
| `-m1` | 1,17 s | 2,03 s | | `-m6` | 9,40 s | 10,84 s |
| `-m2` | 1,96 s | 2,81 s | | `-m7` | 9,21 s | 10,75 s |
| `-m3` | 3,42 s | 4,16 s | | `-m8` | 9,30 s | 11,00 s |
| `-m4` | 4,93 s | 6,41 s | | `-m9` | 8,99 s | 10,81 s |
| `-m5` | 7,07 s | 8,74 s | | `-mx` | 8,95 s | 11,02 s |

En los siete corpus PArc también queda por delante o empatado dentro del ruido en todos los niveles. Los márgenes de tamaño de `-m5`/`-m6` en el corpus heterogéneo son chicos (0,04–0,14 %).

## Reproducir

```sh
ARC_EXE=/ruta/Arc.exe bash tests/bench_vs_freearc.sh un-directorio
```

Los números son de una máquina y una corrida; sirven para comparar la misma metodología, no como garantía absoluta.
