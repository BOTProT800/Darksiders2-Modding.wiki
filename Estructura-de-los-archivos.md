Así está organizada la instalación del juego:

```text
Darksiders II Deathinitive Edition/
├── Darksiders2.exe
└── media/
    ├── manifest.bin          índice: en qué .upak está cada archivo y dónde
    ├── media.upak            ~7 GB: texturas, modelos, interfaz, sonido…
    ├── maps.upak             mapas
    ├── anim_streams.upak     streams de animación, sin índice
    ├── sounds_streamed/PC/   audio de Wwise (core.pck, en.pck, es.pck)
    ├── video/                vídeos Bink (.bik) y subtítulos
    └── scripts.obsp          scripts del juego
```

## Paquetes y rutas virtuales

Dentro de `media.upak` y `maps.upak` hay **1.681 paquetes con 75.627 archivos**, de
los que **15.254 son texturas DDS**. `manifest.bin` es el índice de los dos `.upak`:
dice en qué paquete está cada archivo y en qué posición.

Cada archivo tiene una **ruta virtual**, por ejemplo:

```text
media/ui/ui_shell/newgameplus.dds
media/characters/death/death_head.2
media/ui/ui_icons_small/ui_hudicon_passiveability_improved_agility.dds
```

Las rutas virtuales usan `/` y empiezan por `media/`. Las herramientas de extracción
las conservan como carpetas.

## Un mod es una carpeta con la ruta virtual

Para sustituir un archivo, crea una carpeta que repita su ruta virtual:

```text
MiMod/
└── media/ui/ui_shell/newgameplus.dds
```

Con [Darksiders2DLL](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Darksiders2DLL),
esa carpeta va dentro de `mods/`, junto a `Darksiders2.exe`. Con el
[Darkside Mod Manager](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Darkside-Mod-Manager),
la instalas desde el programa como carpeta, ZIP o RAR.

## Ver también

[Formatos de archivo](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Formatos-de-archivo):
qué tipos de archivo hay dentro de los paquetes y qué se sabe de cada uno.
