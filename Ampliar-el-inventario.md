> **Estado: experimental, sin probar en partidas.** Las pruebas confirman que la DLL
> entrega el archivo modificado, pero no cómo se comporta el inventario. **Prueba
> siempre con una copia de tu partida.**

[Darksiders2DLL](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Darksiders2DLL)
puede cambiar cuántos objetos caben en cada categoría del inventario de Death. Lo
hace con una copia modificada de `media/scripts.obsp` en la que solo cambian siete
números. No sirve para editar otros scripts.

## Categorías

| Categoría | Huecos originales |
|---|---|
| `PrimaryWeapon` (arma principal) | 21 |
| `SecondaryWeapon` (arma secundaria) | 21 |
| `Shoulder` (hombreras) | 21 |
| `Talisman` (talismán) | 21 |
| `BodyArmor` (armadura) | 22 |
| `Gauntlet` (guanteletes) | 22 |
| `Boot` (botas) | 22 |

Puedes subir cada valor hasta 255 o dejarlo igual; no se pueden bajar. 255 es un
límite de la DLL, no una cantidad probada en el juego.

## Crear el mod

El repositorio de la DLL incluye un generador que parte de tu `scripts.obsp` y crea
el mod fuera de la carpeta del juego:

```powershell
# Todas las categorías a 42
.\scripts\prepare_inventory_mod.ps1 `
  -OutputDirectory .\build\inventory-mods\010_more_inventory -Slots 42

# Solo algunas categorías
.\scripts\prepare_inventory_mod.ps1 `
  -OutputDirectory .\build\inventory-mods\010_more_inventory `
  -CategorySlots @{PrimaryWeapon=42; BodyArmor=60}
```

Si el juego no está en la carpeta por defecto de Steam, añade
`-GameDirectory 'RUTA_DEL_JUEGO'`. El generador se niega a trabajar si tu
`scripts.obsp` no es el original compatible.

Copia la carpeta `010_more_inventory` dentro de `mods/`:

```text
mods/
  010_more_inventory/
    media/
      scripts.obsp
```

Y añade esta línea a la sección `[loader]` que ya tienes en el INI:

```ini
scripts=inventory
```

Con `scripts=observe` la DLL solo registra lo que haría, sin cambiar nada.

## Comprobar

En el log busca:

| Evento | Significa |
|---|---|
| `INVENTORY_SCRIPT_CANDIDATE` | Mod elegido y cantidades aceptadas |
| `INVENTORY_SCRIPT_HOOK_ACTIVE` | La DLL está preparada; todavía no prueba nada |
| `INVENTORY_SCRIPT_OPENS` con `redirected` mayor que 0 | El juego ha leído tu copia |
| `INVENTORY_SCRIPT_REJECTED` o `INVENTORY_SCRIPT_HOOK_FAILED` | Motivo del rechazo |

Si solo ves `HOOK_ACTIVE` sin aperturas redirigidas, el juego leyó los scripts antes
de que la DLL estuviera lista.

En el juego, con la copia de tu partida, prueba a recoger, equipar, vender, guardar
y volver a cargar objetos por encima del límite original. No se sabe todavía si los
objetos equipados cuentan.

## Quitar el mod

Antes de quitarlo, **reduce los objetos de cada categoría al límite original**. No
se ha probado qué pasa con una partida que lo supera. Después saca la carpeta de
`mods/` o pon `scripts=off`.

## Compartir

`scripts.obsp` contiene todos los scripts del juego. Para compartir tu cambio,
comparte las cantidades y el generador, no el archivo.

**Fuentes:** [INVENTARIO.md](https://github.com/BOTProT800/Darksiders2DLL/blob/main/distribution/INVENTARIO.md)
e [INVENTORY_SCRIPT.md](https://github.com/BOTProT800/Darksiders2DLL/blob/main/research/INVENTORY_SCRIPT.md)
de Darksiders2DLL.
