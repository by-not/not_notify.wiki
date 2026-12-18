# not_notify

Muestra avisos en cinco canales. La guía reúne las funciones para crear, actualizar y retirar cada tipo de aviso.

## Documentación

- [Instalación y ejemplos en Pawn](https://github.com/by-not/not_notify/wiki/Guia)
- [Cambios, migración y pruebas](https://github.com/by-not/not_notify/wiki/Cambios)
- [Referencia en español](https://github.com/by-not/not_notify/blob/main/README.es.md) · [English README](https://github.com/by-not/not_notify/blob/main/README.md)

## Mejoras de esta versión

- Los cinco canales actualizan las cadenas directamente cuando se conserva la altura del aviso.
- Los temporizadores comprueban la generación del slot. Un vencimiento anterior ya no puede eliminar un aviso que lo reemplazó.
- Se ajustaron el tratamiento del texto y los saltos de línea. Puedes configurar el ancho con `MAX_WIDTH_MESSAGE` y redirigir el sonido con `NOTIFY_PLAY_SOUND`.
