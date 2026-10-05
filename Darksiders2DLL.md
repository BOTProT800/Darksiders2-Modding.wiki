[Darksiders2DLL](https://github.com/BOTProT800/Darksiders2DLL) carga mods sueltos al
arrancar el juego. Se instala como `dinput8.dll` junto a `Darksiders2.exe`, lee los
mods de la carpeta `mods/` y abre los paquetes del juego solo para lectura: nunca
modifica los `.upak`.

> **Estado:** código abierto, sin versión compilada publicada todavía. Para usarla
> hoy hay que compilarla; las instrucciones están en el
> [README de la DLL](https://github.com/BOTProT800/Darksiders2DLL#construcción-y-comprobaciones).

## Requisitos

- Windows x64 (las pruebas se hicieron en Windows 11).
- El `Darksiders2.exe` con SHA-256
  `5580738EF70BC5BBCC72D7DC4A9C319956CD14DBFEF6F9DBEC54C1B5D97799FB`. Con otro
  ejecutable la DLL se carga, pero desactiva los mods.
- No tener otro `dinput8.dll`. **No puede convivir con el DLL Loader de LOKI** ni con
  los mods que dependen de él (Custom FOV, DS2LM…).

## Instalar

1. Cierra el juego. Extrae el paquete en una carpeta **fuera** de la del juego y
   consérvalo: lo necesitarás para desinstalar.
2. Desde esa carpeta, en PowerShell (ajusta la ruta):

   ```powershell
   .\Install.ps1 -GameDirectory 'C:\Program Files (x86)\Steam\steamapps\common\Darksiders II Deathinitive Edition'
   ```

   El script comprueba el juego y el paquete y crea `Darksiders2DLL.ini` si no
   existe. No se eleva, no cambia las políticas de PowerShell y no abre el juego.
3. Crea la carpeta `mods/` con tus mods y abre el juego normalmente, sin
   permisos de administrador. Los mods se leen al iniciar el juego; no hay recarga
   en caliente.

Si ya existe un `dinput8.dll`, la instalación se detiene y muestra su hash. Cuando
sepas qué es, puedes autorizar exactamente esa copia con
`-ReplaceSha256 'HASH'`: se guarda como `dinput8.dll.ds2-backup` y se restaura al
desinstalar.

**Instalación manual:** guarda fuera de la carpeta del juego cualquier `dinput8.dll`
anterior y copia `dinput8.dll` (y `Darksiders2DLL.ini`, si no existe) junto al
ejecutable. No la copies a System32 ni uses `regsvr32`. En este caso tendrás que
desinstalarla también a mano.

## Añadir mods

Cada subcarpeta de `mods/` es un mod, y dentro repite la ruta virtual del juego,
empezando por `media/`:

```text
Darksiders2.exe
dinput8.dll
Darksiders2DLL.ini
mods/
  010_mi_mod/
    media/ui/ui_core/ui_icon_highlight.dds
  020_otro_mod/
    media/characters/death/reaper_scythe_diff.dds.png
```

- **Prioridad:** si dos mods cambian el mismo archivo, gana el primero en orden
  alfabético del nombre de carpeta, sin distinguir mayúsculas. Los prefijos `010_`,
  `020_`… sirven para ordenar.
- **Desactivar un mod:** sácalo de `mods/`. Renombrarlo dentro solo cambia su
  prioridad.
- **Qué se carga:** texturas DDS y PNG. Los modelos `.2` y el `scripts.obsp` del
  inventario solo si los activas en el INI. El resto de archivos se ignora.
- **Límites:** 64 MiB por archivo y 256 MiB para el conjunto de reemplazos.

## Comprobar y desinstalar

Con el juego cerrado, desde la carpeta del paquete:

```powershell
# Comprueba el ejecutable y la DLL instalada
.\Install.ps1 -GameDirectory 'RUTA_DEL_JUEGO' -Action Verify

# Desinstala y restaura el dinput8.dll anterior, si lo había
.\Install.ps1 -GameDirectory 'RUTA_DEL_JUEGO' -Action Uninstall
```

La desinstalación conserva tus mods, el INI, los logs y los archivos del juego.
Para actualizar, desinstala con el paquete anterior e instala el nuevo.

## Seguridad

Una DLL tiene los mismos permisos que el juego. Comprueba el hash del paquete con el
que publique el autor por un canal de confianza; ni la DLL ni los scripts están
firmados. Más detalle en la
[revisión de seguridad](https://github.com/BOTProT800/Darksiders2DLL/blob/main/distribution/SEGURIDAD.md).

## Ver también

- [Configuración del INI](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Configuración-del-INI)
- [Logs y problemas](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Logs-y-problemas)

**Fuente:** [INSTALACION.md](https://github.com/BOTProT800/Darksiders2DLL/blob/main/distribution/INSTALACION.md)
de Darksiders2DLL.
