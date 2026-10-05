Hay dos formas de instalar mods. Las dos usan la misma estructura de carpetas: la
ruta virtual del archivo del juego.

| | Darkside Mod Manager | Darksiders2DLL |
|---|---|---|
| Cómo funciona | Sustituye el archivo dentro del `.upak`, después de guardar una copia del original | Se instala como `dinput8.dll` y carga los mods de la carpeta `mods/` al arrancar el juego; no toca los `.upak` |
| Formato del mod | Carpeta, ZIP o RAR con la ruta del juego | `mods/<nombre>/media/…` |
| Qué admite | Texturas del mismo tamaño y formato | Texturas (también otra resolución y PNG), forma de modelos `.2` e inventario |
| Límite principal | El paquete modificado tiene que caber en el espacio del original, con un margen de unos cientos de bytes | Solo funciona con un `Darksiders2.exe` concreto (ver [Primeros pasos](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Primeros-pasos)) |
| Deshacer | «Restaurar todo» en el propio programa | Sacar el mod de `mods/` o desinstalar la DLL |

La DLL es de código abierto, pero todavía no hay una versión compilada publicada:
por ahora hay que compilarla.

## ¿Cuál elijo?

- **Texturas del mismo tamaño y formato:** sirven los dos.
- **Texturas más grandes, PNG, modelos o inventario:** la DLL.
- **Usas el DLL Loader de LOKI** o mods que dependen de él, como Custom FOV o DS2LM:
  el Mod Manager. La DLL ocupa el mismo `dinput8.dll` y no pueden convivir.

## Páginas de cada método

- [Darksiders2DLL](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Darksiders2DLL)
- [Darkside Mod Manager](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Darkside-Mod-Manager)
