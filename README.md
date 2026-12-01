# VEO Control – CD Toledo

App web para registrar y controlar el uso de las cámaras VEO del CD Toledo: grabaciones por equipo, préstamos (recogida y devolución), calendario, estadísticas y configuración de equipos, cámaras y entrenadores.

## Uso

- Abre la dirección de GitHub Pages en el móvil.
- Pulsa **Instalar app** en la cabecera. En iPhone: Safari › Compartir › *Añadir a pantalla de inicio*.
- Funciona sin conexión una vez abierta por primera vez.

## Datos

Los datos se guardan **en el navegador de cada dispositivo**: no se comparten entre móviles.
Para pasar datos de un dispositivo a otro: *Ajustes › Importar / exportar › Copia de seguridad*.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app completa |
| `manifest.webmanifest` | Nombre, icono y colores al instalarla |
| `sw.js` | Permite instalarla y abrirla sin conexión |
| `icons/` | Iconos de la app |

## Publicar una versión nueva

1. Sustituye `index.html`.
2. En `sw.js`, sube el número de `CACHE` (por ejemplo `veo-control-v2`) para que los móviles descarguen la versión nueva.
