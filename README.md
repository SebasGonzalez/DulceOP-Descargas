# DulceOP para Windows

DulceOP te ayuda a entender qué está consumiendo recursos en tu PC y a decidir qué cambios hacer. Puedes revisar uso de CPU, RAM y GPU, identificar aplicaciones con alto consumo y ajustar procesos concretos cuando necesitas recursos para trabajar, jugar o transmitir.

## Descargar e instalar

[Abre Releases para descargar DulceOP alfa 23](https://github.com/SebasGonzalez/DulceOP-Descargas/releases/tag/v1.0.0-alpha.23).

- **Instalador para Windows x64.** Descarga `DulceOP-1.0.0-alpha.23-Instalador-win-x64.exe` y sigue el asistente. Instala DulceOP en Archivos de programa y crea un acceso en Inicio. Windows pide permisos de administrador. Si falta .NET Desktop Runtime 8 x64, el asistente lo descarga desde Microsoft.
- **ZIP para Windows x64.** Extrae todo el archivo a una carpeta y abre `DulceOP.App.exe`. Requiere .NET Desktop Runtime 8 x64. Para actualizar la edición ZIP, extrae la versión nueva en otra carpeta.
- **Archivos `.sha256`.** Contienen la huella SHA-256 del instalador y del ZIP. Puedes comparar el valor de PowerShell con el del archivo correspondiente.

```powershell
Get-FileHash -Algorithm SHA256 .\DulceOP-1.0.0-alpha.23-Instalador-win-x64.exe
```

La alfa se distribuye para Windows 10 y 11 de 64 bits. La disponibilidad de sensores depende del equipo, sus controladores y los permisos de Windows.

## Qué puedes hacer

| Pantalla | Función |
| --- | --- |
| **Resumen y Rendimiento** | Consultar CPU, RAM, GPU y temperaturas, según los sensores disponibles. |
| **Análisis** | Generar un informe con las lecturas disponibles, hallazgos y los procesos con mayor consumo. **Ver proceso** abre la fila correspondiente. |
| **Procesos** | Ordenar por memoria o CPU, solicitar el cierre normal de una aplicación seleccionada y, cuando corresponde, reducir o restaurar su prioridad. La acción **Finalizar proceso** exige confirmación. |
| **Alertas** | Vigilar los umbrales configurados de RAM, CPU y temperatura. El aviso de RAM abre la lista ordenada por memoria. **Cerrar y medir RAM** muestra la memoria disponible antes y después de un cierre confirmado. |
| **Optimización segura** | Revisar una propuesta y elegir las aplicaciones a las que quieres reducir la prioridad de CPU. Puedes deshacer el cambio desde la sesión. DulceOP respeta los juegos y programas de transmisión reconocidos y las aplicaciones que hayas protegido. |
| **Juegos y directos** | Ver aplicaciones reconocidas como OBS Studio, TikTok LIVE Studio y Streamlabs Desktop. La conexión local con OBS WebSocket permite consultar el estado de la emisión, FPS de renderizado y cuadros omitidos o descartados cuando OBS los reporta. |
| **Energía** | Seleccionar un plan disponible de Windows y restaurar el plan anterior. |
| **Limpieza y Servicios** | Consultar la información disponible sobre almacenamiento y servicios de Windows. |
| **Configuración y Actualizaciones** | Ajustar alertas y apariencia, administrar aplicaciones protegidas y buscar nuevas versiones. |

La medición de RAM muestra el cambio neto del equipo e incluye la actividad de otras aplicaciones. Reducir la prioridad de CPU puede ayudar a distribuir tiempo de procesamiento. Los resultados en juegos y transmisiones dependen de la carga y del hardware.

## Actualizar sin perder preferencias

Desde la alfa 23, DulceOP consulta este repositorio al iniciar y cada seis horas mientras se ejecuta. También puedes pulsar **Actualizaciones → Buscar actualización**. Si hay un instalador más reciente para tu canal, el aviso abre la pantalla donde puedes elegir **Instalar actualización**.

DulceOP descarga el instalador x64, verifica su tamaño y la huella SHA-256 publicada, guarda una copia de las preferencias y abre el asistente con tu autorización. El asistente instala los archivos de la nueva versión en Archivos de programa.

- Tus preferencias se guardan en `%LOCALAPPDATA%\DulceOP\config.json`.
- La copia previa se guarda en `%LOCALAPPDATA%\DulceOP\Updates\config-anterior.json`, cuando existe un archivo de configuración.
- Los informes y las sesiones se guardan en tu perfil. La consulta de actualizaciones conecta con GitHub sin pedir una cuenta.

## Prueba piloto en Windows

DulceOP está en alfa. La alfa 23 ya se probó en el equipo de desarrollo. Buscamos confirmar el mismo recorrido en portátiles y equipos de escritorio con distintas configuraciones de Windows.

1. Instala DulceOP y ábrelo desde Inicio. Anota la versión que aparece en **Acerca de**.
2. Abre **Resumen → Analizar PC**. Comprueba que aparezcan las lecturas que tu equipo ofrece.
3. Abre una aplicación de prueba, por ejemplo Bloc de notas con un documento nuevo. Desde **Procesos**, localízala y solicita su cierre normal. Si aparece un aviso de RAM, prueba **Revisar uso de RAM → Cerrar y medir RAM** con esa misma aplicación de prueba.
4. Cambia una preferencia de DulceOP, cierra la app y vuelve a abrirla. Comprueba si el cambio se conserva. En **Actualizaciones → Buscar actualización**, anota el mensaje que aparece.

El instalador de la alfa 23 todavía carece de firma de editor. Si Windows bloquea la instalación, anota el mensaje exacto de Windows para el informe.

Usa el formulario de GitHub para anotar la versión de DulceOP, la versión de Windows y los pasos exactos. Los informes son públicos. Comparte solo el mensaje relevante y oculta nombres de usuario, rutas personales, claves y otros datos privados en las capturas. [Reportar un problema o resultado de prueba](https://github.com/SebasGonzalez/DulceOP-Descargas/issues/new?template=prueba-windows.yml)

[Ver historial de versiones](https://github.com/SebasGonzalez/DulceOP-Descargas/releases)
