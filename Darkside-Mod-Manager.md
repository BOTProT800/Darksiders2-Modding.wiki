Darkside Mod Manager instala mods sustituyendo el archivo dentro del `.upak` del
juego. Antes de cada cambio guarda una copia del original.

## Cuándo usarlo

- Para texturas del mismo tamaño y formato que el original.
- Si ya usas el DLL Loader de LOKI o mods que dependen de él (Custom FOV, DS2LM):
  Darksiders2DLL no puede convivir con ellos y el Mod Manager no ocupa `dinput8.dll`.

Para texturas más grandes, PNG, modelos o inventario, usa
[Darksiders2DLL](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Darksiders2DLL).

## Formato del mod

Una carpeta, un ZIP o un RAR que repite la ruta virtual del archivo:

```text
MiMod/
└── media/ui/ui_shell/newgameplus.dds
```

## Límite de espacio

El paquete modificado tiene que caber en el espacio que ocupaba el original, con un
margen de unos cientos de bytes. Una textura con más resolución o más mipmaps que la
original casi nunca cabe.

El programa tiene una prueba en seco (`--dry-run`) que, sin tocar el juego, comprueba
que el DDS coincide con el original en tamaño, dimensiones, formato y mipmaps.

## Deshacer

Usa «Restaurar todo» en el propio programa. Si además quieres asegurarte de que los
`.upak` son los originales, en Steam usa *Verificar integridad de los archivos*.

> Si cambias de método, restaura antes todo con el Mod Manager. Darksiders2DLL solo
> sustituye archivos cuyo original reconoce por su hash, así que necesita los
> paquetes sin modificar.
