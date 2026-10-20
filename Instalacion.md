# Instalación

## Linux x64

Es un ejecutable de Free Pascal; no enlaza bibliotecas de compresión de terceros. Necesita una glibc compatible con la del sistema donde se compiló.

```sh
chmod +x parc
install -m 755 parc ~/.local/bin/parc   # o /usr/local/bin/parc con sudo
parc                                    # muestra la versión y la ayuda
```

Comprobar:

```sh
parc 2>&1 | head -1     # PArc 0.0.1 — archivador .parc
```

## Windows 7+ (x86/x64)

Usá el `.exe` de 64 bits o el de 32 bits, según corresponda:

```bat
parc.exe a copia.parc C:\datos -m4
parc.exe t copia.parc
```

Para tenerlo en el `PATH`, copiá el `.exe` a una carpeta incluida en `PATH` o agregá su carpeta desde *Propiedades del sistema → Variables de entorno*. No requiere instalador ni runtimes de Visual C++.

Probado en Windows 10 Enterprise LTSC x64 y Windows 7 SP1 x64, con los binarios de 32 y 64 bits.

## Desde el código

Ver [[Compilar]]. Resumen:

```sh
./build.sh linux64
./build.sh win64
./build.sh win32
```

Los binarios quedan en `build/linux64/parc`, `build/win64/parc.exe` y `build/win32/parc.exe`.
