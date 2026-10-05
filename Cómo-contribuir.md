¿Has descubierto algo de un formato o tienes un truco que funciona? Cualquiera puede
proponer cambios.

## Cómo se edita esta wiki

- **Con permiso de edición:** usa el botón *Edit* de cada página o *New Page* para
  crear una. También puedes clonar la wiki con git:

  ```text
  git clone https://github.com/BOTProT800/Darksiders2-Modding.wiki.git
  ```

- **Sin permiso:** abre un [issue](https://github.com/BOTProT800/Darksiders2-Modding/issues)
  con lo que sabes y de dónde sale.

Explica en el mensaje de cada edición qué cambias.

## Reglas

- **Cita siempre la fuente.** Un enlace, un commit, un hilo o «probado por mí en la
  versión X». Si es una deducción, dilo.
- **No subas archivos del juego**, ni siquiera fragmentos. Describe rutas, tamaños y
  formatos.
- **Indica el estado** de cada técnica:
  - **Probado:** el cambio se ha visto en el juego.
  - **Experimental:** pasa las pruebas, pero falta confirmarlo en el juego.
  - **Solo extracción:** se puede sacar, pero no volver a meter.
- **Escribe para quien empieza.** Pasos numerados, rutas completas y qué debe ver al
  final.

## Crear una página

- El título de la página es su nombre: «Mi página» queda en la dirección
  `…/wiki/Mi-página`.
- Enlaza a otras páginas con su dirección completa, por ejemplo
  `https://github.com/BOTProT800/Darksiders2-Modding/wiki/Primeros-pasos`.
- Añádela a la barra lateral (la página `_Sidebar`), en la sección que le corresponda.
- No hace falta repetir el título al principio: la wiki ya lo muestra.

Puedes partir de esta plantilla:

```markdown
> **Estado:** Probado / Experimental / Solo extracción.

Qué consigue esta guía, en una o dos frases.

Necesitas:

- …

## 1. Primer paso

…

## Comprobar

Qué debes ver en el juego o en el log.

## Deshacer

Cómo volver al estado original.

**Fuente:** enlace.
```
