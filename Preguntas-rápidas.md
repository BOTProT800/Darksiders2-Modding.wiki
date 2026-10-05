Respuestas cortas a lo que más se pregunta. Cada una enlaza a la página con el detalle.

### ¿Qué versión del juego necesito?

Darksiders II Deathinitive Edition para Windows; las herramientas se han probado con
la de Steam (App ID 388410). La edición original de 2012 no está verificada. La DLL
además exige un `Darksiders2.exe` concreto: mira
[Primeros pasos](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Primeros-pasos).

### ¿Qué es un mod aquí?

Una carpeta que repite la ruta virtual del archivo del juego que quieres cambiar.
Por ejemplo, para cambiar `media/ui/ui_shell/newgameplus.dds`:

```text
MiMod/
└── media/ui/ui_shell/newgameplus.dds
```

Más en [Estructura de los archivos](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Estructura-de-los-archivos).

### ¿Mod Manager o DLL?

Para texturas del mismo tamaño y formato sirven los dos. Para texturas más grandes,
PNG, modelos o inventario, la DLL. Si usas el DLL Loader de LOKI, el Mod Manager.
Comparación completa en [Elegir método](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Elegir-método).

### ¿Puedo usar Darksiders2DLL junto al DLL Loader de LOKI, Custom FOV o DS2LM?

No. Las dos se instalan como `dinput8.dll` junto a `Darksiders2.exe` y solo puede
haber una. Quita una antes de instalar la otra.

### Mi textura no cambia en el juego

Casi siempre es un DDS distinto del original: otra resolución, otro formato
comprimido o mipmaps de más. Repasa [Texturas DDS](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Texturas-DDS)
y, si usas la DLL, busca el motivo en el log
([Logs y problemas](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Logs-y-problemas)).

### ¿Dónde están los logs de la DLL?

En `%LOCALAPPDATA%\Darksiders2DLL\logs`.

### ¿Cómo desactivo un mod de la DLL?

Saca su carpeta de `mods/`. Renombrarla dentro de `mods/` solo cambia su prioridad.

### ¿Se puede cambiar el audio, los textos o las animaciones?

Hoy solo se pueden extraer. Mira [Audio](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Audio)
y [Formatos de archivo](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Formatos-de-archivo).

### ¿Puedo compartir mis mods?

Comparte solo lo que tengas derecho a distribuir. Un archivo completo del juego,
como `scripts.obsp`, contiene contenido de sus propietarios: en esos casos comparte
el procedimiento o el generador, no el archivo.
