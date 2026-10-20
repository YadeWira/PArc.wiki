# PArc

**PArc 0.0.1** es un archivador de línea de comandos escrito en Free Pascal para **Windows 7+ (x86/x64)** y **Linux x64**. Usa su propio formato, **`.parc`**, heredero del contenedor de FreeArc: fechas en nanosegundos, atributos de Windows, permisos y enlaces de Unix, bloques sólidos, recuperación Reed–Solomon, volúmenes y cifrado autenticado.

> **Alcance:** PArc lee y escribe **solamente `.parc`**. No lee ni escribe `.arc`; ese formato y los demás contenedores (`.zip`, `.7z`, `.rar`) están en [FreeArc-ex](https://github.com/YadeWira/FreeArc-ex).
>
> La **creación de SFX** (`-sfx`) fue descartada en 0.0.1. Los SFX existentes se listan, verifican y extraen; al actualizarlos se conserva su módulo.

## Empezar en 30 segundos

```sh
parc a copia.parc carpeta -m4        # crear (m4 = nivel por defecto)
parc l copia.parc                    # listar
parc t copia.parc                    # verificar CRCs
parc x copia.parc -dprestaurado      # extraer conservando rutas
parc e copia.parc -dprestaurado      # extraer sin rutas
```

En Windows, `parc.exe` se usa igual desde `cmd` o PowerShell.

## Documentación

- [[Instalacion|Instalación]] — binarios y compilación.
- [[Comandos]] — `l`, `lb`, `t`, `x`, `e`, `a`, `u`, `f`, `d`, `r`.
- [[Opciones]] — referencia completa y códigos de salida.
- [[Compresion|Compresión y niveles]] — métodos, `-m1`…`-mx`, bloques sólidos.
- [[Recuperacion-y-volumenes|Recuperación y volúmenes]] — `-rr` y `-v`.
- [[Cifrado]] — `-p`, `-hp` y algoritmos.
- [[Formato]] — el contenedor `.parc`.
- [[Benchmarks]] — comparación con FreeArc 0.67.1.
- [[Compilar]] — `build.sh` y toolchains.
- [[Pruebas]] — qué se prueba y cómo.
- [[Limitaciones-y-FAQ|Limitaciones y FAQ]].
- [[Version-0.0.1|Versión 0.0.1]].

## Enlaces

- Código y *issues*: <https://github.com/YadeWira/PArc>
- Manual completo: [docs/USO.md](https://github.com/YadeWira/PArc/blob/main/docs/USO.md)
- Formato: [docs/formato/FORMATO-PARC.md](https://github.com/YadeWira/PArc/blob/main/docs/formato/FORMATO-PARC.md)
- Estado del proyecto: [docs/ESTADO.md](https://github.com/YadeWira/PArc/blob/main/docs/ESTADO.md)
