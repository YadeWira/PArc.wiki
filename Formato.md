# Formato `.parc`

`.parc` conserva la estructura del contenedor de FreeArc y agrega campos opcionales:

- **Bloques**: HEADER, DATA, DIR, FOOTER y RECOVERY, con los mismos tipos y descriptores.
- **Directorio**: nombres UTF-8, tamaños, CRC, fecha de segundo (columna base) y campos opcionales:
  - `MTIME_NS_DELTA` (tag 7): fecha en nanosegundos como delta zigzag VInt, sin pérdida.
  - atributos de Windows y modo/permisos de Unix.
  - enlaces simbólicos y junctions.
- **Métodos**: las mismas cadenas que FreeArc (`lzma:...`, `rep:...+...`, `4x4:...`, etc.).
- **Recuperación**: Reed–Solomon `parc-rs1`; el XOR rotativo de `.arc` ya no existe.
- **Cifrado**: cadena de método + AES/Blowfish/Serpent/Twofish, con etiqueta HMAC-SHA512.
- **Volúmenes**: el mismo archivo cortado en `.001`, `.002`…

La versión del formato que entiende esta versión es **1**. El detalle completo, con tablas de tags y reglas de escritura, está en [FORMATO-PARC.md](https://github.com/YadeWira/PArc/blob/main/docs/formato/FORMATO-PARC.md).

PArc **no** lee `.arc`; para ese formato usar [FreeArc-ex](https://github.com/YadeWira/FreeArc-ex).
