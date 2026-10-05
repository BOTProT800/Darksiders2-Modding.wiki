Darksiders2DLL escribe un log por sesión en:

```text
%LOCALAPPDATA%\Darksiders2DLL\logs
```

Cada archivo tiene un límite de 16 MiB. Las sesiones anteriores no se borran solas:
puedes borrarlas a mano con el juego cerrado.

## Arranque correcto

Busca estos eventos, en este orden:

| Evento | Significa |
|---|---|
| `BUILD_SUPPORTED` | El `Darksiders2.exe` es el compatible |
| `LOADER_CONFIG` | El INI se ha leído y aceptado |
| `GENERAL_DDS_CATALOG_READY` | La lista de texturas de tus mods está preparada |
| `INTERNAL_ASSET_OVERRIDE_ACTIVE` | Los reemplazos están activos |

## Eventos por tipo de mod

| Tipo | Funciona | Problema |
|---|---|---|
| Textura exacta | `GENERAL_DDS_OVERRIDE_HIT` con `replacement_written=true` y `replacement_verified=true` | `GENERAL_DDS_OVERRIDE_FAILED` |
| Textura HD o PNG | `NATIVE_TEXTURE_OVERRIDE_HIT` | `NATIVE_TEXTURE_FALLBACK`, `NATIVE_TEXTURE_CONTRACT_REJECTED` |
| Modelo | `MODEL_OVERRIDE_HIT changed=true replacement_written=true replacement_verified=true` | `MODEL_OVERRIDE_FAILED` |
| Inventario | `INVENTORY_SCRIPT_OPENS` con `redirected` mayor que cero | `INVENTORY_SCRIPT_REJECTED`, `INVENTORY_SCRIPT_HOOK_FAILED` |

Con `mode=observe` no hay reemplazos; en su lugar aparece `…_WOULD_OVERRIDE`, por
ejemplo `GENERAL_DDS_VERIFIED_WOULD_OVERRIDE`.

Un evento correcto en el log no basta: confirma siempre el cambio en el juego.

## Por qué se desactivan los mods

| Evento | Qué significa |
|---|---|
| `BUILD_UNSUPPORTED` | Tu `Darksiders2.exe` no es el compatible. Ver [Primeros pasos](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Primeros-pasos) |
| `CONFIG_REJECTED` | Error en el INI. Ver [Configuración del INI](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Configuración-del-INI) |
| `MOD_INDEX_FAILED` | No se pudo preparar el índice de la carpeta `mods/`; el log indica el motivo |
| `ASSET_FALLBACK` | Se usan los archivos originales; el log indica el motivo |

## Mi mod no aparece

1. Comprueba la ruta: dentro del mod debe empezar por `media/` y repetir la del
   juego letra por letra.
2. Comprueba la prioridad: otro mod con nombre anterior en orden alfabético puede
   estar ganando.
3. Comprueba el formato y los mipmaps de la textura. Ver
   [Texturas DDS](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Texturas-DDS).
4. Busca la ruta del archivo en el log: un rechazo conserva el original y explica
   por qué.

Con muchos DDS, preparar la lista puede tardar. Las lecturas que el juego haga
antes de que esté lista usan los archivos originales.

## Si aparece un fallo de escritura

Si ves `GENERAL_DDS_OVERRIDE_FAILED` o `MODEL_OVERRIDE_FAILED`, deja de usar ese mod
y cierra el juego normalmente. La DLL bloquea más escrituras hasta que reinicies,
pero no puede deshacer una escritura a medias.

**Fuentes:** [INSTALACION.md](https://github.com/BOTProT800/Darksiders2DLL/blob/main/distribution/INSTALACION.md),
[TEXTURAS_HD.md](https://github.com/BOTProT800/Darksiders2DLL/blob/main/distribution/TEXTURAS_HD.md),
[MODELOS_PRUEBA.md](https://github.com/BOTProT800/Darksiders2DLL/blob/main/distribution/MODELOS_PRUEBA.md) e
[INVENTARIO.md](https://github.com/BOTProT800/Darksiders2DLL/blob/main/distribution/INVENTARIO.md)
de Darksiders2DLL.
