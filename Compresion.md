# Compresión y niveles

## Métodos

Todos implementados en Pascal, sin bibliotecas de compresión externas:

`storing`, `lzma`, `ppmd`, `grzip`, `dict`, `rep`, `delta`, `tor` (Tornado), `lzp`, `mm`, `tta`, `4x4`, `exe` (BCJ x86), `lz4`, `dispack070` (DisPack) y `srep` (SREP), solos o en cadena.

```sh
parc a x.parc datos -mlzma
parc a x.parc datos -m"srep+lzma:64mb:max"
parc a x.parc datos -m"exe+dispack070+lzma"
```

## Niveles

- `-m0`: almacenar.
- `-m1`…`-m9`: presets de FreeArc, con ajustes propios de PArc para dar mejor relación y velocidad que FreeArc 0.67.1 (ver [[Benchmarks]]).
- `-mx`: máxima compresión con algoritmos internos (`= -m9`).
- Por defecto: `-m4`.

Los presets eligen el método por tipo de archivo (texto, binario, ya comprimido, WAV/BMP, etc.) y agrupan en bloques sólidos. Se puede cortar con `-s-` (sin sólido), `-se` (por extensión), `-s<N>f` (N archivos) o `-s<N>m` (tamaño mínimo).

## Qué esperar

- `-m1`…`-m3`: rápidos, ideales para uso interactivo.
- `-m4`/`-m5`: equilibrio.
- `-m6`…`-mx`: textos y binarios grandes; más memoria y tiempo.

Los benchmarks locales y la metodología están en [[Benchmarks]]. Los compresores externos de FreeArc (precomp, ECM, JPG, PPMonstr, Durilca, CCM, etc.) quedaron fuera de alcance.
