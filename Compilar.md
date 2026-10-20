# Compilar

## Requisitos

- Free Pascal **3.2 o superior**.
- Para Windows cruzado: los compiladores `fpc-win64` y `fpc-win32`; definí `FPC_CROSS` con la carpeta que los contiene (el `build.sh` trae una ruta por defecto del entorno de desarrollo).
- No se enlazan bibliotecas de compresión de C.

## Linux x64

```sh
./build.sh linux64     # build/linux64/parc
```

## Windows x64 / x86

```sh
./build.sh win64       # build/win64/parc.exe
./build.sh win32       # build/win32/parc.exe
```

`./build.sh all` compila las tres plataformas.

## Estructura

```
src/                     fuentes Pascal
docs/                    manual y formato
tests/                   pruebas, oráculos y fuzzers
reference/freearc-0.67/  solo Compression/: fuentes C de referencia
build.sh                 compilación
```

Los binarios no necesitan instalador. Ver [[Instalacion]] y [[Pruebas]].
