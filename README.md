# DulceOP para Windows

DulceOP es una aplicación de diagnóstico y optimización para PC con Windows. Muestra lecturas de CPU, RAM y GPU cuando el equipo las ofrece, y permite actuar con un clic o revisar los procesos por separado. Este repositorio contiene documentación y descargas, no el código fuente.

## Descargar

| Versión | Canal | Descarga |
| --- | --- | --- |
| **1.0.0 alfa 33** | Prelanzamiento para pruebas en Windows x64 | [Instalador, SHA-256 y notas](https://github.com/SebasGonzalez/DulceOP-Descargas/releases/tag/v1.0.0-alpha.33) |
| 1.0.0 alfa 31 | Prelanzamiento anterior | [Instalador y notas](https://github.com/SebasGonzalez/DulceOP-Descargas/releases/tag/v1.0.0-alpha.31) |

El instalador incluye .NET Desktop 10, requiere permisos de administrador y **no tiene firma de editor**. La huella SHA-256 comprueba que el archivo coincide con el publicado, no identifica al editor. Si Windows lo bloquea, no desactives sus protecciones. Consulta la [guía de instalación y actualizaciones](docs/instalacion.md).

## Qué puedes hacer

- **Básico.** En **Resumen**, pulsa **Optimizar equipo**. DulceOP revisa las tareas de fondo sin que tengas que elegir procesos ni preparar una lista. Si es seguro, puede solicitar un cierre normal de una tarea; si no admite cierre y falta RAM, puede intentar reducir la memoria residente de una tarea sin cerrarla. Se abstiene si detecta un juego o una aplicación de transmisión reconocidos, o si no puede comprobar la seguridad de la acción.
- **Avanzado.** En **Procesos**, puedes revisar tareas y elegir acciones manuales por separado. En **Configuración → Avanzado** están las alertas, aplicaciones protegidas y opciones de importación, exportación y restablecimiento. **Análisis** ofrece recomendaciones locales; no aplica cambios por sí solo.
- **Programa beta.** El espacio por invitación incorpora una medición local de RAM de un minuto. El alta en DulceOP aún no está habilitada en la descarga pública. Puedes [solicitar una invitación](docs/programa-beta.md) y participar en las pruebas de la alfa sin estar inscrito.

La RAM disponible es una lectura de todo Windows. La memoria que deja de ocupar un proceso no siempre equivale al espacio que queda disponible. No se han comprobado mejoras de FPS ni superioridad frente a PC Manager.

## Optimización de un clic

![Resumen de DulceOP alfa 33 al abrir, con el botón Optimizar equipo](docs/capturas/alfa33-resumen.png)

Captura de la alfa 33 al abrir el panel, antes de que termine la primera lectura. No corresponde a un resultado de rendimiento.

## Primer inicio y ayuda

| Bienvenida | Primer análisis |
| --- | --- |
| ![Pantalla de bienvenida de DulceOP](docs/capturas/01-bienvenida.png) | ![Paso de la guía para analizar el equipo](docs/capturas/02-primer-analisis.png) |

Capturas de referencia de la **alfa 31**. La [guía de instalación](docs/instalacion.md) describe los pasos de la alfa 33.

- [Solicitar acceso al programa beta](docs/programa-beta.md)
- [Reportar un problema o resultado de prueba](https://github.com/SebasGonzalez/DulceOP-Descargas/issues/new?template=prueba-windows.yml)
- [Ver el historial de versiones](https://github.com/SebasGonzalez/DulceOP-Descargas/releases)
