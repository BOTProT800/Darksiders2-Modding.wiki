> **Estado: experimental.** Pasa las pruebas, pero falta confirmar el resultado en
> el juego. Solo funciona con [Darksiders2DLL](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Darksiders2DLL).

Con `textures=native` (el valor por defecto del
[INI](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Configuración-del-INI)),
la DLL acepta texturas con otra resolución y PNG, incluso rectangulares. Por
ejemplo, una textura de 512 × 512 puede sustituirse por una de 2048 × 2048 o de
1024 × 256. La DLL crea la textura nueva con sus propios mipmaps y no toca los
paquetes del juego.

## Archivos

Un DDS usa la ruta de siempre:

```text
mods/mi_mod/media/characters/death/reaper_scythe_diff.dds
```

Un PNG va en la misma carpeta, con cualquiera de estos dos nombres:

```text
reaper_scythe_diff.dds.png
reaper_scythe_diff.png
```

Los dos sustituyen a `reaper_scythe_diff.dds`. **No pongas un DDS y un PNG para el
mismo archivo dentro de un mod**: la DLL rechaza los dos.

## Formatos y límites

- **DDS:** BGRA8, BC1/DXT1, BC2/DXT3 o BC3/DXT5. El original también tiene que estar
  en uno de esos formatos.
- **PNG:** se convierte a BGRA8 con todos los mipmaps. No se cambia el tamaño ni el
  perfil de color. Para controlar la compresión o los mipmaps, prepara un DDS.
- **Tamaño:** hasta 16384 por lado (tu tarjeta gráfica puede admitir menos), 64 MiB
  por textura y 256 MiB en total. En un PNG cuenta el archivo y además todos sus
  píxeles y mipmaps ya descomprimidos.
- **No admitido:** cabecera DX10, cubemaps, arrays, volúmenes y texturas dinámicas.

Un PNG ocupa más memoria que un DDS comprimido. Una textura de 2048 × 2048 usa unas
16 veces más que una de 512 × 512 con el mismo formato.

Los mipmaps de un PNG se calculan promediando canales. Eso no es correcto para mapas
de normales: para ellos, mejor un DDS preparado a mano.

## Comprobar

En el log busca:

| Evento | Significa |
|---|---|
| `NATIVE_TEXTURE_OVERRIDE_HIT` | La textura nueva se creó. Confirma en el juego cómo se ve |
| `NATIVE_TEXTURE_FALLBACK` | Falló al crearla y se usó la original |
| `NATIVE_TEXTURE_CONTRACT_REJECTED` | No cumple los límites; se usa la original |

Si tienes el paquete de pruebas de la DLL, puedes revisar antes tus archivos:

```text
offline_tests.exe --texture-check CARPETA_O_ARCHIVO
offline_tests.exe --texture-catalog CARPETA_JUEGO CARPETA_MODS
```

**Fuente:** [TEXTURAS_HD.md](https://github.com/BOTProT800/Darksiders2DLL/blob/main/distribution/TEXTURAS_HD.md)
de Darksiders2DLL.
