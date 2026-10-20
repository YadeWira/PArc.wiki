# Cifrado

```sh
parc a secreto.parc datos -pclave          # cifra los datos
parc a secreto.parc datos -hpclave         # cifra también directorio y footer
parc x secreto.parc -pclave -dp/salida     # al leer, la clave
parc l secreto.parc -pclave                # con -hp hace falta la clave para listar
```

- Algoritmos: AES (por defecto AES-256/CTR), Blowfish, Serpent y Twofish; tamaño y modo se pueden indicar, p. ej. `-ae=serpent-256/cfb`.
- Derivación de clave PBKDF2 con 200.000 iteraciones.
- Cifrado autenticado: cada bloque lleva una etiqueta HMAC-SHA512 truncada; una clave incorrecta o datos alterados se detectan.
- `-p` sin valor pide la contraseña por consola. `-hp` sin valor también.
- Código de salida 5 si falta la contraseña o es incorrecta.
- Los archivos cifrados con versiones anteriores de PArc se siguen leyendo y actualizando.

Ver [[Opciones]] y el detalle en [FORMATO-PARC.md](https://github.com/YadeWira/PArc/blob/main/docs/formato/FORMATO-PARC.md).
