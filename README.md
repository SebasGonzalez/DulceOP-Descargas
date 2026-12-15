# DulceOP para Windows

DulceOP te ayuda a entender qué está consumiendo recursos en tu PC y a decidir qué cambios hacer. Puedes revisar uso de CPU, RAM y GPU, identificar aplicaciones con alto consumo y ajustar procesos concretos cuando necesitas recursos para trabajar, jugar o transmitir.

## Descargar e instalar

[Abre Releases para descargar DulceOP alfa 31](https://github.com/SebasGonzalez/DulceOP-Descargas/releases/tag/v1.0.0-alpha.31).

- **Instalador para Windows x64.** Descarga `DulceOP-1.0.0-alpha.31-Instalador-win-x64.exe` y sigue el asistente. Instala DulceOP en Archivos de programa y crea un acceso en Inicio. Windows pide permisos de administrador. El paquete incluye .NET Desktop 10 x64.
- **Archivo `.sha256`.** Contiene la huella SHA-256 del instalador. Puedes cotejarla con el valor de PowerShell.

```powershell
Get-FileHash -Algorithm SHA256 .\DulceOP-1.0.0-alpha.31-Instalador-win-x64.exe
```

La alfa se distribuye para ediciones x64 de Windows compatibles con .NET 10. La disponibilidad de sensores depende del equipo, sus controladores y los permisos de Windows. [Compatibilidad de Windows con .NET 10](https://learn.microsoft.com/dotnet/core/install/windows#supported-versions)

## Qué puedes hacer

| Pantalla | Función |
| --- | --- |
| **Resumen y Rendimiento** | Consultar CPU, RAM, GPU y temperaturas, según los sensores disponibles. |
| **Análisis** | Generar un informe con las lecturas disponibles, hallazgos y los procesos con mayor consumo. **Ver proceso** abre la fila correspondiente. |
| **Procesos** | Ordenar por memoria o CPU, solicitar el cierre normal de una aplicación seleccionada y, cuando corresponde, reducir o restaurar su prioridad. La acción **Finalizar proceso** exige confirmación. |
| **Alertas** | Vigilar los umbrales configurados de RAM, CPU y temperatura. El aviso de RAM abre la lista ordenada por memoria. **Cerrar y medir RAM** muestra la memoria disponible antes y después de un cierre confirmado. |
| **Optimización segura** | Pulsa **Optimizar ahora** para recortar memoria residente en tareas de fondo elegibles y enviar temporales antiguos a la Papelera. Los cierres en lote se limitan a tareas previamente autorizadas. **Último resultado guardado** conserva las acciones y lecturas de Windows al reabrir DulceOP. |
| **Juegos y directos** | Consultar métricas de emisión y cuadros omitidos cuando OBS los reporta vía WebSocket local. Para TikTok LIVE Studio se muestran CPU y RAM por proceso en Windows. Las métricas propias de la emisión de TikTok se indican como no disponibles. |
| **Energía** | Seleccionar un plan disponible de Windows y restaurar el plan anterior. |
| **Limpieza y Servicios** | Consultar la información disponible sobre almacenamiento y servicios de Windows. |
| **Configuración y Actualizaciones** | Ajustar alertas y apariencia, administrar aplicaciones protegidas y buscar nuevas versiones. |

La medición de RAM muestra el cambio neto del equipo e incluye la actividad de otras aplicaciones. Reducir la prioridad de CPU puede ayudar a distribuir tiempo de procesamiento. Los resultados en juegos y transmisiones dependen de la carga y del hardware.

En la prueba de la alfa 31 instalada, con 75 % de RAM en uso, **Optimizar ahora** recortó la memoria residente de dos tareas que siguieron abiertas y envió un temporal de prueba a la Papelera. Windows reportó **1.938,9 → 2.328,3 MiB disponibles** (**+389,4 MiB netos** durante la prueba). La actualización conservó la configuración byte por byte.

## Actualizar sin perder preferencias

Desde la alfa 23, DulceOP consulta este repositorio al iniciar y cada seis horas mientras se ejecuta. También puedes pulsar **Actualizaciones → Buscar actualización**. Si hay un instalador más reciente para tu canal, el aviso abre la pantalla donde puedes elegir **Instalar actualización**.

DulceOP descarga el instalador x64, verifica su tamaño y la huella SHA-256 publicada, guarda una copia de las preferencias y abre el asistente con tu autorización. El asistente instala los archivos de la nueva versión en Archivos de programa.

- Tus preferencias se guardan en `%LOCALAPPDATA%\DulceOP\config.json`.
- **Actualizaciones → Abrir último respaldo** muestra la copia de las preferencias y del último resultado disponible.
- El último resultado de limpieza se guarda en `%LOCALAPPDATA%\DulceOP\ultima-optimizacion.json`.
- Los informes y las sesiones se guardan en tu perfil. La consulta de actualizaciones conecta con GitHub sin pedir una cuenta.

## Guía de primer inicio

Estas capturas muestran los pasos de la guía incluida en la alfa 31. Podés omitirla o volver a verla desde **Configuración**.

| Bienvenida | Primer análisis |
| --- | --- |
| ![Paso 1. Bienvenida de DulceOP y acceso a Resumen](docs/capturas/01-bienvenida.png) | ![Paso 2. Dónde iniciar el primer análisis](docs/capturas/02-primer-analisis.png) |

| Optimización segura | Volver a ver la guía |
| --- | --- |
| ![Paso 3. Cómo revisar la optimización y analizar el equipo](docs/capturas/03-optimizacion-segura.png) | ![Botón Volver a ver la guía en Configuración](docs/capturas/04-reabrir-guia.png) |

## Prueba piloto en Windows

DulceOP está en alfa. Buscamos confirmar instalación, diagnóstico y optimización en portátiles y equipos de escritorio con distintas configuraciones de Windows.

También buscamos personas que abran DulceOP por primera vez. Probá encontrar **Analizar PC** sin ayuda y contanos qué botón esperabas encontrar, dónde dudaste o qué mensaje te resultó confuso.

1. Instala DulceOP y ábrelo desde Inicio. Anota la versión que aparece en **Acerca de**.
2. Abre **Resumen → Analizar PC**. Comprueba que aparezcan las lecturas que tu equipo ofrece.
3. Abre una aplicación de prueba, por ejemplo Bloc de notas con un documento nuevo. Desde **Procesos**, localízala y solicita su cierre normal. Si aparece un aviso de RAM, prueba **Revisar uso de RAM → Cerrar y medir RAM** con esa misma aplicación de prueba.
4. Pulsa **Optimización segura → Optimizar ahora** y revisa el resultado. Cierra y vuelve a abrir DulceOP. Comprueba que **Último resultado guardado** muestra el resultado de la prueba y que tus preferencias se conservan.

El instalador de la alfa 31 carece de firma de editor. Si Windows bloquea la instalación, anota el mensaje exacto de Windows para el informe.

Usa el formulario de GitHub para anotar la versión de DulceOP, la versión de Windows y los pasos exactos. Los informes son públicos. Comparte solo el mensaje relevante y oculta nombres de usuario, rutas personales, claves y otros datos privados en las capturas. [Reportar un problema o resultado de prueba](https://github.com/SebasGonzalez/DulceOP-Descargas/issues/new?template=prueba-windows.yml)

[Ver historial de versiones](https://github.com/SebasGonzalez/DulceOP-Descargas/releases)
