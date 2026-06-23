# Visibilidad de Obra — panel de partes y traspasos

Panel web autocontenido para dar **visibilidad de obra** a una oficina técnica: los
encargados registran el **parte diario** de cada obra (ejecutado, pendiente,
adicionales, materiales, incidencias, % de avance) y la oficina ve el estado de todas
las obras de un vistazo, con alertas de obras "sin parte".

Incluye **traspaso de obra** entre encargados: cuando uno deja la obra, genera un
resumen (precargado desde el último parte) que el que entra recibe completo.

## Características

- Tablero de obras con frescura del último parte (hoy / 2 días / sin parte) y % de avance
- Parte diario por obra con historial
- Traspaso de obra entre encargados con resumen autogenerado
- KPIs: obras activas, partes de hoy, obras sin parte, traspasos pendientes
- Datos en el navegador (localStorage), export/import JSON y **botón de datos de ejemplo**
- Preparado para un backend opcional (webhook) en modo multi-dispositivo
- 100% navegador, sin dependencias (un solo `index.html`)

## Uso

Abre `index.html` y pulsa **"Cargar datos de ejemplo"** para ver el panel con datos de
muestra, o empieza a registrar los partes de tus obras.
