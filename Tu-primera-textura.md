En esta guía cambias un icono pequeño del árbol de habilidades, lo ves en el juego y
deshaces el cambio. Es la misma textura con la que se probó por primera vez
Darksiders2DLL, así que se sabe que funciona.

| | |
|---|---|
| Archivo | `media/ui/ui_icons_small/ui_hudicon_passiveability_improved_agility.dds` |
| Tamaño | 64 × 64 |
| Formato | DXT5 (BC3), DDS tradicional sin cabecera DX10 |
| Mipmaps | Ninguno: un solo nivel |
| Dónde se ve | Árbol de habilidades |

Necesitas:

- Haber hecho los [Primeros pasos](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Primeros-pasos).
- [Darksiders2DLL](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Darksiders2DLL)
  instalada, o el [Darkside Mod Manager](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Darkside-Mod-Manager).
- Un editor con soporte DDS: [Paint.NET](https://www.getpaint.net/) lo abre sin
  plugins; [GIMP](https://www.gimp.org/) también, desde la versión 2.10.

## 1. Extrae el original

Con Darkstractor, extrae el archivo de arriba. Guarda esta copia sin tocar: la
necesitarás para comparar y para volver atrás.

## 2. Edita una copia

1. Copia el DDS a una carpeta de trabajo.
2. Ábrelo en tu editor y haz un cambio que se note, por ejemplo cambiar el color.
3. **No cambies el tamaño**: tiene que seguir siendo 64 × 64.

## 3. Guarda con el mismo formato

Guarda como DDS con estas opciones:

- **Formato:** BC3 / DXT5. En Paint.NET evita las opciones marcadas «DX 10+»:
  escriben una cabecera DX10 y la DLL la rechaza.
- **Mipmaps:** desactiva «Generar mipmaps». El original no tiene, y los mipmaps de
  más son el error más común.

Es normal que el editor cambie algún campo de la cabecera, como el número de
mipmaps de 0 a 1: los dos valores significan un solo nivel.

## 4. Crea el mod

Con Darksiders2DLL, coloca el archivo en la carpeta del juego así:

```text
Darksiders II Deathinitive Edition/
└── mods/
    └── 010_mi_primera_textura/
        └── media/ui/ui_icons_small/ui_hudicon_passiveability_improved_agility.dds
```

Con el Mod Manager, crea la misma estructura a partir de `media/` en una carpeta
(o un ZIP) e instálala desde el programa.

## 5. Pruébalo

1. Abre el juego y carga una partida.
2. Abre el árbol de habilidades y busca el icono.
3. Con la DLL, abre el último log de `%LOCALAPPDATA%\Darksiders2DLL\logs` y busca
   `GENERAL_DDS_OVERRIDE_HIT` con `replacement_written=true` y
   `replacement_verified=true`.

Si no cambia, mira [Logs y problemas](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Logs-y-problemas).

## 6. Deshaz el cambio

- **DLL:** cierra el juego y saca `010_mi_primera_textura` de la carpeta `mods/`.
- **Mod Manager:** usa «Restaurar todo».

Vuelve a abrir el juego: el icono debe ser el original.

## Siguiente paso

- [Texturas DDS](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Texturas-DDS):
  cómo averiguar el formato de cualquier textura.
- [Texturas HD y PNG](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Texturas-HD-y-PNG):
  texturas con otra resolución.

**Fuente:** [ASSET_EVIDENCE.md](https://github.com/BOTProT800/Darksiders2DLL/blob/main/research/ASSET_EVIDENCE.md)
de Darksiders2DLL.
