Lo que se sabe hoy de cada formato. Esta página es el sitio para documentar lo que
vayas descubriendo: añade siempre de dónde sale la información.

## Contenedores

| Archivo | Qué es | Qué se sabe |
|---|---|---|
| `manifest.bin` | Índice de `media.upak` y `maps.upak` | Versión 13 (`0x0D`) en la Deathinitive Edition de Steam. Usa offsets de 64 bits, guarda rutas legibles y conserva hashes de 64 bits |
| `.upak` | Archivo de paquetes | `media.upak` y `maps.upak` contienen 1.681 paquetes OBPK con 75.627 archivos. `anim_streams.upak` no tiene índice |
| Paquete OBPK | Grupo de archivos dentro de un `.upak` | Tiene tabla de nombres y tipos de sus archivos (algunos la omiten). Sus datos pueden ser un único flujo zlib para todos los archivos (`stream`) o un bloque por archivo (`blocks`) |
| `scripts.obsp` | Scripts del juego | Empieza por `OBSP`. Solo se ha documentado la parte del inventario de Death: ver [Ampliar el inventario](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Ampliar-el-inventario) |
| `.pck` | Paquete de audio de Wwise | Ver [Audio](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Audio) |

## Archivos dentro de los paquetes

| Extensión | Qué es | Estado |
|---|---|---|
| `.dds` | Textura | Se puede modificar. Ver [Texturas DDS](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Texturas-DDS) |
| `.2` | Modelo 3D | Se puede cambiar la forma. Ver [Modelos (.2)](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Modelos) |
| `.wem`, `.bnk` | Sonidos y bancos de Wwise | Solo extracción |
| `.bmat` | Material, probablemente | Sin documentar |
| `.anm` | Animación, probablemente | Sin documentar |
| `.gfx` | Interfaz, probablemente | Sin documentar |
| `.loc` | Textos traducidos, probablemente | Sin documentar |
| `.o3d`, `.bod`, `.4` | — | Sin documentar |

«Probablemente» quiere decir que la función se deduce de la extensión y del nombre de
los archivos, sin haberse confirmado.

## Modelos `.2`

Lo que se sabe del formato `.2` de la Deathinitive Edition:

- Está relacionado con el formato DCM de la edición original.
- Puede tener varias mallas, estáticas o con esqueleto (skinned), y un campo de un
  byte indica el tipo de malla.
- Los vértices de las mallas con esqueleto guardan juntas la posición, la normal y la
  tangente; la componente Z de la normal aparece duplicada.
- Incluye índices, UV, colores, pesos, huesos, materiales y cajas de límites.

Ejemplo: `death_head.2` (la cabeza de Death) ocupa 148.961 bytes y tiene cuatro
mallas. `death.2` es otro archivo, de 381.861 bytes.

## Fuentes

- [CREDITS.md](https://github.com/BOTProT800/Darksiders2DLL/blob/main/CREDITS.md),
  [ASSET_EVIDENCE.md](https://github.com/BOTProT800/Darksiders2DLL/blob/main/research/ASSET_EVIDENCE.md),
  [MODELOS_PRUEBA.md](https://github.com/BOTProT800/Darksiders2DLL/blob/main/distribution/MODELOS_PRUEBA.md),
  [INVENTORY_SCRIPT.md](https://github.com/BOTProT800/Darksiders2DLL/blob/main/research/INVENTORY_SCRIPT.md)
  y [PLAN_MAESTRO.md](https://github.com/BOTProT800/Darksiders2DLL/blob/main/PLAN_MAESTRO.md)
  de Darksiders2DLL.
- La investigación de la comunidad citada en
  [Créditos](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Créditos).
