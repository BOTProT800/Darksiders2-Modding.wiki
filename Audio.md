> **Estado:** el audio solo se puede extraer. Todavía no hay un método probado para
> sustituirlo en el juego.

El juego usa Wwise. El audio está en dos sitios:

| Dónde | Qué hay |
|---|---|
| `media/sounds_streamed/PC/` | Paquetes de Wwise: `core.pck` y uno por idioma, como `en.pck` y `es.pck` |
| Dentro de los `.upak` | Archivos `.wem` (sonidos) y `.bnk` (bancos de sonido) |

## Herramientas

| Herramienta | Para qué sirve |
|---|---|
| [vgmstream](https://github.com/vgmstream/vgmstream) | Reproduce y convierte a WAV formatos de juegos, entre ellos los de Wwise |
| [wwiser](https://github.com/bnnm/wwiser) | Lee los bancos `.bnk` y genera archivos `.txtp` para escucharlos con vgmstream |
| [ww2ogg](https://github.com/hcs64/ww2ogg) | Convierte `.wem` con Vorbis a `.ogg` |

Los `.wem` y `.bnk` de los `.upak` hay que extraerlos antes con Darkstractor.

## Qué falta por investigar

- Cómo reconstruir un `.pck` o un `.bnk` con audio nuevo.
- Si el juego acepta un `.pck` de otro tamaño.
- Qué identificador de Wwise corresponde a cada sonido o diálogo.

Si descubres algo, mira [Cómo contribuir](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Cómo-contribuir).
