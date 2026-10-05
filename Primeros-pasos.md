Antes de instalar ningún mod, comprueba tu versión del juego y prepara una forma de
volver atrás.

## 1. Comprueba tu versión

Necesitas Darksiders II Deathinitive Edition para Windows. Las herramientas se han
probado con la versión de Steam (App ID 388410); la edición original de 2012 no está
verificada.

Darksiders2DLL solo funciona con este `Darksiders2.exe`:

```text
SHA-256: 5580738EF70BC5BBCC72D7DC4A9C319956CD14DBFEF6F9DBEC54C1B5D97799FB
```

Para comprobarlo, abre PowerShell en la carpeta del juego y ejecuta:

```powershell
Get-FileHash .\Darksiders2.exe
```

Si el hash es otro, la DLL se carga pero desactiva los mods. El Darkside Mod Manager
no depende de este hash.

La carpeta del juego en Steam suele ser:

```text
C:\Program Files (x86)\Steam\steamapps\common\Darksiders II Deathinitive Edition
```

## 2. Prepara la vuelta atrás

- **Con la DLL** no se modifica ningún `.upak`. Para volver atrás basta con sacar los
  mods de `mods/` o desinstalar la DLL. Guarda fuera de la carpeta del juego
  cualquier `dinput8.dll` que ya tengas.
- **Con el Mod Manager** se modifican los `.upak`. El programa guarda una copia del
  original antes de cada cambio y tiene «Restaurar todo».
- **Si algo sale mal**, en Steam puedes usar *Propiedades → Archivos instalados →
  Verificar integridad de los archivos* para recuperar los archivos originales.
- **Antes de probar cambios de inventario**, haz una copia de tu partida.

## 3. Hábitos que ahorran problemas

- Cierra el juego antes de instalar o desinstalar nada.
- Haz un cambio cada vez y pruébalo en el juego antes del siguiente.
- No ejecutes el juego como administrador.
- Guarda los archivos originales que extraigas: los necesitarás para comparar.

## Siguiente paso

[Elegir método](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Elegir-método)
y después [Tu primera textura](https://github.com/BOTProT800/Darksiders2-Modding/wiki/Tu-primera-textura).
