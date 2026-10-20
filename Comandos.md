# Comandos

Sintaxis general:

```sh
parc <comando> <archivo.parc> [archivos/máscaras...] [opciones]
```

| comando | qué hace |
|---|---|
| `l` | lista el contenido (nombres, tamaños, fechas, CRC) |
| `lb` | lista los bloques internos: método, tamaños, posición |
| `t` | verifica descomprimiendo y comparando CRC, sin escribir |
| `x` | extrae conservando las rutas |
| `e` | extrae sin rutas (todo al directorio de destino) |
| `a` | agrega y reemplaza; crea el archivo si no existe |
| `u` | agrega y reemplaza solo si el archivo del disco es más nuevo; crea si no existe |
| `f` | actualiza solo los archivos que ya están en el archivo, si el del disco es más nuevo |
| `d` | borra del archivo los nombres o máscaras indicados |
| `r` | repara con el registro de recuperación; escribe `fixed.<nombre>` |

## Ejemplos

```sh
# crear y verificar
parc a backup.parc documentos fotos -m5 -rr3%
parc t backup.parc

# listar y buscar
parc l backup.parc
parc l backup.parc "*.txt"

# extraer con y sin rutas
parc x backup.parc -dp/salida
parc e backup.parc -dp/salida

# actualizar y borrar
parc u backup.parc documentos
parc f backup.parc documentos
parc d backup.parc "*.tmp"

# reparar un archivo dañado
parc r backup.parc
```

## stdin/stdout

- `parc a salida.parc -sinombre.txt -` agrega lo que llega por stdin.
- `parc x archivo.parc dato.txt -so` escribe el contenido extraído a stdout.
- `parc a - archivos...` escribe el archivo `.parc` a stdout.
- `parc l -`, `parc t -`, `parc x -` leen el archivo desde stdin (se usa un temporal interno porque el footer está al final).

## Códigos de salida

| código | significado |
|---|---|
| 0 | todo bien |
| 1 | error de uso: opción desconocida, faltan argumentos, archivo bloqueado o inexistente en `f`/`d` |
| 2 | datos dañados (CRC/estructura); en `r`, sectores irrecuperables |
| 3 | método que PArc no sabe comprimir o descomprimir |
| 4 | error de E/S (no se pudo abrir/crear un archivo) |
| 5 | contraseña faltante o incorrecta |
| 6 | terminó, pero algunos archivos no se pudieron leer y no se agregaron |
| 130 | cancelado con Ctrl-C |
