# Pruebas

La suite usa `.parc` y las fuentes C de `reference/freearc-0.67/Compression/` como oráculo de códecs. No requiere FreeArc para usar PArc.

```sh
./build.sh linux64
bash tests/cli.sh
bash tests/stdio.sh tests/volumes.sh
bash tests/rs_recovery.sh tests/parc_crypt.sh
bash tests/dispack.sh tests/srep.sh tests/bcj.sh
bash tests/run_tornado_tests.sh tests/crypto_vectors.sh
bash tests/run_lzma_tests.py build/tests/test_lzma
sudo bash tests/fixes.sh          # máscaras, enlaces, disco lleno, FAT32
python3 tests/fuzz.py build/linux64/parc 100 build/linux64/parc
```

- `tests/cli.sh`: humo de los 10 comandos, opciones y códigos de salida.
- `fixes.sh` necesita `sudo` para probar disco lleno, FAT32 y enlaces.
- Los tests de códecs comparan contra los decodificadores C de FreeArc; los de LZMA también contra liblzma.
- Fuzzing: 100 variantes corruptas sin crashes ni cuelgues.

Estado de la versión 0.0.1: ver [[Version-0.0.1]].
