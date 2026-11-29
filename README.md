# IWBYUnlocker

Herramienta para Windows 10 y Windows 11 que gestiona el desbloqueo automático de `Minecraft.Windows.exe` mediante la inyección en segundo plano de `IWannaBeYours.dll`.

## Qué hace

- Descarga automáticamente `IWannaBeYours.dll` en `%LOCALAPPDATA%\IWannaBeYours\` y la inyecta en el proceso `Minecraft.Windows.exe`.
- **Unlock**: cierra el juego si está abierto, descarga la DLL, activa el desbloqueo y abre Minecraft inyectándola automáticamente.
- **Lock**: desactiva el desbloqueo, cierra `Minecraft.Windows.exe` y elimina la DLL descargada.
- **Segundo plano y bandeja del sistema**: al cerrar la ventana con `X` se oculta en la bandeja del sistema (system tray); desde el ícono puedes darle clic para abrir o clic derecho para elegir **Open** o **Exit**.
- **Inicio automático con Windows**: al abrirlo se registra en el arranque de Windows (`--background`) para iniciar oculto al encender la PC y actualiza su ruta automáticamente si mueves el `.exe`.
- **Persistencia**: guarda el estado (`UNLOCKED` / `LOCKED`) en `%LOCALAPPDATA%\IWannaBeYours\unlock.state` para conservarlo tras reiniciar.
- **Auto-update**: comprueba automáticamente si existe una versión nueva en el repositorio, la descarga y actualiza el ejecutable.
