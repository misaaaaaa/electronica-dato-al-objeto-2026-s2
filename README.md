# electronica-dato-al-objeto-2026-s2

repositorio del curso de electrónica digital: del dato al objeto, de la escuela de artes visuales de la universidad de chile

## Planificación

| clase | día     | clase                                                                                               |
|-------|---------|---------------------------------------------------------------------------------------------------- |
| [01](clases/clase01/README.md) |   5 ago |  ONLINE: bitácora, lista de materiales, programa, introducción github, preguntar por compu, referentes      |
| [02](clases/clase02/README.md) |  12 ago | PRESENCIAL: charla Sean Moscoso |
| [03](clases/clase03/README.md) |  19 ago | ONLINE: Intro programación en processing: variables, funciones, strings, print, primitivas |
| [04](clases/clase04/README.md) |  26 ago | PRESENCIAL: charla Aarón Montoya |
| [05](clases/clase05/README.md) |   2 sept | Continuación de Processing: uso de variables de tiempo, construcción de afiche dinámico |
| [06](clases/clase06/README.md) |   9 sept | evaluación 1 |
| x     |  16 sept | feriado |
| [07](clases/clase07/README.md) |  23 sept | Intro programación en arduino, señal digital, morse |
| [08](clases/clase08/README.md) |  30 sept | Señales analógicas de entrada y salida |
| [09](clases/clase09/README.md) |   7 oct | i2c y pantallas oled 096 |
| [10](clases/clase10/README.md) |  14 oct | processing, texto, cámara |
| [11](clases/clase11/README.md) |  21 oct | encoder y motor paso a paso |
| [12](clases/clase12/README.md) |  28 oct | datos de gps |
| [13](clases/clase13/README.md) |   4 nov | revisión de referentes y discusión |
| [14](clases/clase14/README.md) |  11 nov | presentación anteproyecto |
| [15](clases/clase15/README.md) |  18 nov | proyecto |
| [16](clases/clase16/README.md) |  25 nov | proyecto |
| [17](clases/clase17/README.md) |   2 dic | proyecto |
| [18](clases/clase18/README.md) |  11 dic | examen |

## Bitácoras de estudiantes

| #  | estudiante      | enlace                                                                                   |
|----|----------------|------------------------------------------------------------------------------------------|
| 01 | Ameli Aravena | 🟢 [NagaiAmeli](https://github.com/NagaiAmeli/bitacora-electronica-digital) |
| 02 | Nicolás Gálvez | 🟢 [enyi2306](https://github.com/enyi2306/Bit-cora_Electronica_Digital-/tree/main) |
| 03 | Josefina Guerrero | 🟢 [Josefina-Guerrero-Espinoza](https://github.com/Josefina-Guerrero-Espinoza/Bitacora-electronica) |
| 04 | Roxanna Martínez | 🟢 [roxannamartineztud](https://github.com/roxannamartineztud/Bitacora-electronica-complementario-2026) |
| 05 | Nicole Prado | 🟢 [nicolerenata01](https://github.com/nicolerenata01/Bitacora-electronica-digital-S2-2026) |
| 06 | Oliver Robles | 🟢 [oliverarqueros](https://github.com/oliverarqueros/electronica-dato-al-objeto-2026) |
| 07 | Vincent (PEV) | 🟢 [vncnt09](https://github.com/vncnt09/bitacora-electronica-digital) |
| 08 | Micaela (PEV) | 🟢 [micaelaabrilhs](https://github.com/micaelaabrilhs/bit-cora-Electr-nica-Digital/blob/main/README.md) |

## Evaluaciones

- Nota 1
    - Un proyecto de resolución de problema interconexión de un sensor y un actuador (50%) 
    - Procesos de bitácora de ejercicios dados clase a clase hasta ese punto
- Nota 2
    - Anteproyecto artístico
    - Procesos de bitácora
- Nota 3
    - Avance de proyecto final en última clse del semestre
    - Documentación en bitácora

La nota final está compuesta de la ponderación de la nota de presentación y la nota de examen. La nota de presentación será el promedio de las 3 notas anteriores, y conformará el 60% de la nota final del curso. El otro 40% corresponde al examen.

## Clonar y actualizar submódulos

Al clonar el repositorio, inicializa los submódulos con:

```sh
git clone --recurse-submodules https://github.com/misaaaaaa/electronica-dato-al-objeto-2026-s2.git
```

Para actualizar el repositorio principal y traer los últimos commits de la rama `main` de cada bitácora, configura este alias una vez:

```sh
git config --local alias.pullall '!git pull && git submodule update --remote'
```

Luego ejecuta `git pullall` desde el repositorio. Los commits nuevos de los submódulos quedan registrados en el repositorio principal; para compartir esas referencias, haz commit y push de los cambios resultantes.
