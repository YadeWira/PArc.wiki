# Limitaciones y FAQ

## ¿PArc lee o escribe `.arc`?

No. Solo `.parc`. Para `.arc` (y `.zip`/`.7z`/`.rar`) usar [FreeArc-ex](https://github.com/YadeWira/FreeArc-ex). PArc tampoco tiene GUI.

## ¿Puedo crear autoextraíbles?

No en 0.0.1. `-sfx` y el módulo `parcsfx` se eliminaron. Los SFX existentes se listan, verifican y extraen; al actualizarlos se conserva el módulo que llevan delante.

## ¿Compatibilidad con FreeArc?

El contenedor `.parc` conserva la estructura y los métodos de FreeArc, pero PArc no es un reemplazo de `.arc`. Los códecs externos de FreeArc (precomp, ECM, JPG, PPMonstr, Durilca, CCM, etc.) no están incluidos.

## SREP

- Decodifica v1–v4 y escribe v3.
- Al comprimir no interpreta todas las opciones del método (`-m0o`, `-m3f`, …); el parser es greedy con lazy matching y 4 candidatos por hash.
- Leer/escribir SREP funciona; el ratio puede ser menor que el del SREP original.

## Recuperación

Solo Reed–Solomon (`parc-rs1`). El XOR rotativo de `.arc` se eliminó. `-rr0%` verifica CRCs pero no repara.

## Plataformas

- Linux **x64**.
- Windows **7+ x86/x64**.
- No hay build de Linux i386 ni ARM en 0.0.1.

## ¿Dónde reporto un bug?

En <https://github.com/YadeWira/PArc/issues>.
