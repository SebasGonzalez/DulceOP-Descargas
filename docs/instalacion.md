# Instalar y actualizar DulceOP

## Antes de instalar

- Necesitas un equipo Windows x64 compatible con [Microsoft .NET 10](https://learn.microsoft.com/dotnet/core/install/windows#supported-versions). El instalador incluye el entorno de escritorio de .NET necesario.
- La alfa 34 es un prelanzamiento. Úsala primero en un entorno de pruebas, guarda tus documentos y no la uses para ensayar durante un directo o una partida importante.
- El instalador solicita permisos de administrador y no tiene firma de editor. Si Windows lo bloquea, no desactives SmartScreen ni otras protecciones.

## Descargar e instalar

1. Abre [Releases](https://github.com/SebasGonzalez/DulceOP-Descargas/releases/tag/v1.0.0-alpha.34) y descarga tanto el instalador x64 como su archivo SHA-256.
2. En PowerShell, desde la carpeta donde guardaste el instalador, ejecuta:

       Get-FileHash -Algorithm SHA256 .\DulceOP-1.0.0-alpha.34-Instalador-win-x64.exe

3. Compara el resultado con el archivo SHA-256 publicado. Si las huellas no coinciden, no ejecutes el instalador. Una coincidencia no sustituye una firma de editor.
4. Sigue el asistente si Windows permite la instalación y abre DulceOP desde Inicio. Confirma que el pie de la ventana muestre **Alfa 34**.

## Actualizar y resguardar preferencias

- Si ya tienes DulceOP, guarda tus preferencias antes de actualizar. La alfa 34 incluye **Actualizaciones → Crear respaldo ahora** y **Abrir último respaldo**. En versiones anteriores, puedes hacer una copia de la carpeta de datos antes de ejecutar un instalador manual.
- Las preferencias están en **%LOCALAPPDATA%\DulceOP\config.json**; el último informe de optimización se guarda por separado. Una copia de preferencias no recupera el trabajo no guardado de una aplicación cerrada.
- El actualizador dentro de DulceOP busca versiones en GitHub y no instala sin autorización. Para el piloto, confirma los cambios de versión y la preservación de tus datos antes de usar la nueva versión a diario.

## Primera prueba

1. En **Resumen**, verifica que la RAM y la CPU tengan lecturas. Si no se puede leer un sensor, debe quedar indicado, no aparecer como cero por defecto.
2. Desde **Resumen**, abre **Ver análisis** y revisa las recomendaciones. No se envían a internet ni se aplican automáticamente.
3. En un entorno de prueba, pulsa **Optimizar equipo**. Anota el motivo si no cambia nada, la acción si se confirma y la RAM disponible inicial, inmediata y al minuto cuando aparezca.
4. Si hay un problema, usa el [formulario de GitHub](https://github.com/SebasGonzalez/DulceOP-Descargas/issues/new?template=prueba-windows.yml). No adjuntes claves, códigos de invitación, rutas personales ni capturas con información privada.
