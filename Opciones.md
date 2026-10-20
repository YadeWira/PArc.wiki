# Opciones

| opción | efecto |
|---|---|
| `-dp<dir>` | directorio de destino al extraer. **Pegado**: `-dp/salida`, `-dpC:\salida` |
| `-o+` / `-o-` | al extraer: sobrescribir / saltear existentes (por defecto pregunta si hay consola) |
| `-snld` | crea también enlaces que apuntan fuera del destino |
| `-so` | `x`/`e`: contenido extraído a stdout |
| `-si[nombre]` | `a`: agrega lo que llega por stdin con ese nombre |
| `-` | archivo de entrada/salida por stdin/stdout |
| `-m<método>` | preset `-m0`…`-m9`, `-mx`, o método explícito (`-mlzma`) |
| `-s...` | bloques sólidos: `-s-` sin sólido, `-se` por extensión, `-s<N>`, `-s<N>f`, `-s<N>m` |
| `-x<máscara>` | excluye archivos. **Pegado**: `-x*.tmp` (entre comillas si el shell expande) |
| `-r` | las máscaras buscan también en subdirectorios |
| `-rr...` | registro de recuperación: `-rr`, `-rr5%`, `-rr10`, `-rr10m`, `-rr10;4096`, `-rr-` |
| `-p<clave>` | cifra los datos; al leer, la clave. `-p` solo la pide por consola |
| `-hp[clave]` | cifra también el directorio y el footer |
| `-ae=<alg>` | algoritmo de cifrado: `aes`, `blowfish`, `serpent`, `twofish`, con tamaño/modo |
| `-v<tamaño>` | volúmenes: `-v100m`, `-v4g`, `-v700000k` (solo `.parc`) |
| `--no-progress` | sin línea de progreso |

`-x` y `-dp` exigen el valor pegado. `-x *.txt` se interpreta como `-x` vacío más una ruta; PArc ahora lo rechaza con un error claro.

Ver también [[Comandos]] y [[Recuperacion-y-volumenes]].
