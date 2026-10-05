## Herramientas del proyecto

| Herramienta | Para qué sirve | Disponible |
|---|---|---|
| Darkstractor | Explorar y extraer todo el contenido del juego sin modificarlo | Sin enlace todavía |
| [Darkside Mod Manager](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Darkside-Mod-Manager) | Instalar mods dentro de los `.upak`, con copia del original y «Restaurar todo» | Sin enlace todavía |
| [Darksiders2DLL](https://github.com/BOTProT800/Darksiders2DLL) | Cargar mods sueltos al arrancar el juego: texturas, modelos e inventario | Código abierto; sin versión compilada todavía |
| ANANSI | Addon de Blender para importar y exportar modelos `.2` | Sin enlace todavía |

## De terceros

| Para | Herramienta |
|---|---|
| Texturas | [Paint.NET](https://www.getpaint.net/) o [GIMP](https://www.gimp.org/) con soporte DDS; [texconv](https://github.com/microsoft/DirectXTex) para convertir por lotes |
| Modelos | [Blender](https://www.blender.org/) 4.2 o posterior |
| Audio | [vgmstream](https://github.com/vgmstream/vgmstream), [wwiser](https://github.com/bnnm/wwiser) y [ww2ogg](https://github.com/hcs64/ww2ogg) |

## Herramientas antiguas de la comunidad

Son anteriores a este proyecto. Sirven como referencia de los formatos y las
herramientas del proyecto se apoyan en su investigación, pero aquí no se han probado.

| Herramienta | Autor | Qué hace |
|---|---|---|
| DS2extract | — | Extractor de los paquetes |
| Scripts `darksiders2.bms` / `darksiders.bms` para [QuickBMS](https://aluigi.altervista.org/quickbms.htm) | QuickBMS es de aluigi; los autores de los scripts no constan | Extraer los paquetes |
| `fmt_DarkSiders2_dcm.py` para Noesis | finale00 (Tsukihime) | Importar modelos DCM |
| `DarkSiders_II_PC.ms` | zaramot | Maxscript para modelos, pesos y huesos |
| Scripts para Blender 2.49 | Szkaradek123 | Importar modelos `.2` de la Deathinitive Edition |

## Mods que ocupan `dinput8.dll`

El **DLL Loader for Darksiders 2** de LOKI, y los mods que dependen de él como
Custom FOV o DS2LM, se instalan como `dinput8.dll`, igual que Darksiders2DLL. No se
pueden usar a la vez: elige uno. Ver
[Elegir método](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Elegir-método).

**Fuente:** [CREDITS.md](https://github.com/BOTProT800/Darksiders2DLL/blob/main/CREDITS.md)
de Darksiders2DLL.
