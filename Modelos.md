> **Estado:** probado solo con la cabeza de Death (`death_head.2`), cuyo cambio se
> vio en el juego el 16 de septiembre de 2026. Con otros modelos es experimental.

Los modelos 3D del juego son archivos `.2`. Hoy se puede cambiar su **forma**
(posiciones, normales y tangentes de los vértices) con el addon de Blender ANANSI y
[Darksiders2DLL](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Darksiders2DLL).
No se pueden añadir ni quitar vértices, ni cambiar UV, pesos, huesos o materiales.

## Qué puedes cambiar

Tu modelo editado debe cumplir todo esto:

- **Mismos vértices y triángulos:** igual cantidad y mismo orden.
- **Dentro de los límites:** cada vértice tiene que quedar dentro de la caja que
  forman los vértices originales.
- **Normales y tangentes válidas:** en mallas con esqueleto, de longitud 1 y
  perpendiculares entre sí.
- **Todo lo demás idéntico:** cabeceras, cajas de límites, índices, UV, colores,
  pesos, huesos y materiales. Las mallas estáticas no se pueden editar todavía.

El addon puede exportar cambios de UV, pesos o cajas, pero la DLL los rechaza.

## Flujo de trabajo

1. Extrae el `.2` original con Darkstractor y guárdalo sin tocar.
2. Impórtalo en Blender (4.2 o posterior) con ANANSI.
3. Mueve vértices sin crear ni borrar ninguno y sin salirte de la forma original.
4. Exporta con ANANSI.
5. Si tienes el paquete de pruebas de la DLL, comprueba la edición:

   ```text
   offline_tests.exe --model-check "C:\original\death_head.2" "C:\editado\death_head.2"
   ```

   `MODEL_CHECK_PASS contract=bounded_shape changed=1` indica una edición válida.
   `changed=0` indica que no hay cambios.
6. Coloca el archivo en su ruta, por ejemplo:

   ```text
   mods/010_mi_modelo/media/characters/death/death_head.2
   ```

   Ojo: `death_head.2` es la cabeza; `death.2` es otro archivo.

## Probar en dos pasos

Primero observa, sin cambiar nada. En el INI:

```ini
[loader]
mode=override
models=observe
```

Carga una partida donde aparezca el modelo y busca en el log
`MODEL_VERIFIED_WOULD_OVERRIDE changed=true`.

Si aparece, cierra el juego, cambia a `models=override_shape` y vuelve a cargar la
misma partida. Busca
`MODEL_OVERRIDE_HIT changed=true replacement_written=true replacement_verified=true`
y revisa el modelo en el juego: orientación, animación, iluminación y si desaparece
al mover la cámara.

`models=override_positions` es el modo anterior: solo acepta cambios de posición.

## Si algo falla

`MODEL_OVERRIDE_FAILED` bloquea todas las escrituras, también las de texturas, hasta
que reinicies. Para volver atrás, cierra el juego y restaura la DLL, el INI y tus
mods desde tu copia de seguridad.

No se pueden modificar esqueletos, animaciones ni colisiones.

**Fuente:** [MODELOS_PRUEBA.md](https://github.com/BOTProT800/Darksiders2DLL/blob/main/distribution/MODELOS_PRUEBA.md)
de Darksiders2DLL.
