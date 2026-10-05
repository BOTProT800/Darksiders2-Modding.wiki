Darksiders2DLL se configura con `Darksiders2DLL.ini`, junto a `Darksiders2.exe`.
Edítalo con texto ASCII y reinicia el juego después de cada cambio.

```ini
[loader]
enabled=true
mode=override
textures=native
models=off
scripts=off
```

Todas las claves van en una sola sección `[loader]`. No dupliques la sección ni
ninguna clave.

## Claves

| Clave | Valores | Por defecto | Qué hace |
|---|---|---|---|
| `enabled` | `true`, `false` | `true` | `false` desactiva el cargador; el juego sigue arrancando con normalidad |
| `mode` | `override`, `observe` | `override` | `observe` registra en el log lo que cambiaría, sin cambiar nada. Bloquea todos los reemplazos: texturas, modelos y scripts |
| `textures` | `native`, `exact` | `native` | `native` admite DDS de otra resolución y PNG. `exact` solo acepta DDS idénticos en formato, tamaño y mipmaps al original |
| `models` | `off`, `observe`, `override_positions`, `override_shape` | `off` | Ver [Modelos (.2)](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Modelos) |
| `scripts` | `off`, `observe`, `inventory` | `off` | Ver [Ampliar el inventario](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Ampliar-el-inventario) |

Si falta el INI se usan los valores por defecto.

## Errores que desactivan el cargador

Para evitar sorpresas, la DLL desactiva los mods si el INI:

- tiene una clave desconocida o repetida, o un valor no válido;
- está vacío, no se puede leer o ocupa más de 16 KiB.

No hay opciones para saltarse las validaciones. El motivo aparece en el log como
`CONFIG_REJECTED`; mira [Logs y problemas](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Logs-y-problemas).

## Recetas

Probar un mod sin aplicarlo:

```ini
[loader]
mode=observe
```

Volver al comportamiento de las primeras versiones (solo texturas exactas):

```ini
[loader]
textures=exact
```

**Fuentes:** [INSTALACION.md](https://github.com/BOTProT800/Darksiders2DLL/blob/main/distribution/INSTALACION.md),
[TEXTURAS_HD.md](https://github.com/BOTProT800/Darksiders2DLL/blob/main/distribution/TEXTURAS_HD.md),
[MODELOS_PRUEBA.md](https://github.com/BOTProT800/Darksiders2DLL/blob/main/distribution/MODELOS_PRUEBA.md) e
[INVENTARIO.md](https://github.com/BOTProT800/Darksiders2DLL/blob/main/distribution/INVENTARIO.md)
de Darksiders2DLL.
