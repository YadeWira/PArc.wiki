# Recuperación y volúmenes

## Registro Reed–Solomon (`-rr`)

PArc escribe paridad **Reed–Solomon** (`parc-rs1`). Detecta y repara daños contiguos o sectores sueltos, no solo un sector por grupo.

```sh
parc a backup.parc datos -rr3%    # ~3 % del tamaño en paridad
parc a backup.parc datos -rr10    # 10 sectores de 512 bytes
parc a backup.parc datos -rr10m   # 10 MB de paridad
parc a backup.parc datos -rr10;4096  # 10 sectores de 4096 bytes
parc a backup.parc datos -rr-     # sin registro
parc a backup.parc datos -rr0%    # solo CRCs: detecta, no repara
```

Sin `-rr`, el valor por defecto depende del tamaño (4 %, 2 % o 1 %). `parc r archivo.parc` verifica y escribe `fixed.<nombre>` si hay daño; el original no se toca. Devuelve 2 si el daño supera lo reparable.

## Volúmenes (`-v`)

```sh
parc a backup.parc datos -v100m
parc x backup.parc.001 -dp/salida
```

- Es el mismo archivo cortado en `.001`, `.002`…; `cat backup.parc.0* > backup.parc` (o `copy /b` en Windows) reconstruye el archivo.
- Al actualizar un archivo en volúmenes se conserva el tamaño y se borran los sobrantes.
- `-rr` protege el conjunto; `parc r` escribe un `fixed.<nombre>` de una sola pieza.
- `-v` no se combina con stdout (`-`) ni con SFX (la creación de SFX ya no existe).

Ver [[Opciones]] y [[Cifrado]].
