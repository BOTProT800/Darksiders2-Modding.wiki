El juego guarda sus texturas como DDS. Hay 15.254 dentro de `media.upak` y
`maps.upak`. Para sustituir una, la regla de oro es:

> Salvo que uses las texturas HD de Darksiders2DLL, exporta el DDS con la **misma
> resolución, el mismo formato y el mismo número de mipmaps** que el original.

Así funciona con el Darkside Mod Manager y con la DLL en modo `textures=exact`. Si
quieres otra resolución o usar PNG, mira
[Texturas HD y PNG](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Texturas-HD-y-PNG).

## Averiguar el formato del original

Los datos que importan están en la cabecera del DDS. Este script de PowerShell los
muestra:

```powershell
$b = [IO.File]::ReadAllBytes('C:\ruta\textura.dds')
[pscustomobject]@{
  Ancho   = [BitConverter]::ToUInt32($b, 0x10)
  Alto    = [BitConverter]::ToUInt32($b, 0x0C)
  Mipmaps = [BitConverter]::ToUInt32($b, 0x1C)
  Formato = [Text.Encoding]::ASCII.GetString($b, 0x54, 4)
}
```

- **Mipmaps:** `0` y `1` significan lo mismo, un solo nivel. Si pone `10`, tu
  exportación también debe tener 10.
- **Formato:** `DXT1`, `DXT3` o `DXT5` son BC1, BC2 y BC3. Si aparece `DX10`, el
  archivo tiene cabecera DX10. Si salen caracteres vacíos, es una textura sin
  comprimir (por ejemplo BGRA8).

## Qué acepta cada método

| | Mod Manager y DLL con `textures=exact` | DLL con `textures=native` |
|---|---|---|
| Resolución | La misma | Cualquiera, hasta 16384 por lado |
| Formato | El mismo | BGRA8, BC1/DXT1, BC2/DXT3 o BC3/DXT5 (el original también debe ser uno de ellos) |
| Mipmaps | Los mismos | Los que lleve tu DDS |
| PNG | No | Sí |
| Cabecera DX10, cubemaps, arrays, volúmenes | No | No |

Además, la DLL limita cada archivo a 64 MiB y el conjunto de reemplazos a 256 MiB.

## Exportar

**Paint.NET** abre y guarda DDS sin plugins. Al guardar:

- Elige el formato del original. Evita las opciones marcadas «DX 10+»: escriben una
  cabecera DX10.
- Marca «Generar mipmaps» solo si el original tiene mipmaps. Paint.NET genera la
  cadena completa.

**GIMP** (2.10 o posterior) exporta DDS con opciones de compresión y de mipmaps
parecidas.

**texconv**, de [DirectXTex](https://github.com/microsoft/DirectXTex), sirve si
necesitas un número exacto de mipmaps o convertir muchos archivos. Por ejemplo, BC3
con un solo nivel y cabecera tradicional:

```text
texconv -f BC3_UNORM -m 1 -dx9 mi_textura.png
```

## Errores comunes

- **Mipmaps de más.** Es el error más frecuente. Comprueba el número del original.
- **Cabecera DX10.** La DLL la rechaza; vuelve a exportar con una opción DX9.
- **Otra resolución sin la DLL.** Con el Mod Manager el paquete debe caber en el
  espacio del original; una textura más grande casi nunca cabe.
- **Ruta mal escrita.** La ruta dentro del mod debe repetir la del juego, empezando
  por `media/`.

**Fuentes:** [INSTALACION.md](https://github.com/BOTProT800/Darksiders2DLL/blob/main/distribution/INSTALACION.md)
y [TEXTURAS_HD.md](https://github.com/BOTProT800/Darksiders2DLL/blob/main/distribution/TEXTURAS_HD.md)
de Darksiders2DLL; [especificación DDS](https://learn.microsoft.com/en-us/windows/win32/direct3ddds/dds-header)
de Microsoft.
