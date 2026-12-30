---
titulo: "Tablero Low Cost de Movimientos y Caja"
contexto: "Estudio Rosso · Automatización para un cliente del estudio"
rol: "Desarrollador de Automatización y Soluciones de Datos"
periodo: "2026"
orden: 5
resumen: "Tablero de movimientos y caja de bajo costo: el equipo del cliente carga los datos en Google Sheets, un repositorio en Python ejecutado con GitHub Actions los sincroniza con Supabase (PostgreSQL) y Looker Studio los muestra en un dashboard. La demo usa datos de prueba."
repo: ""
tags: ["Google Sheets", "Apps Script", "Python", "GitHub Actions", "Supabase", "PostgreSQL", "Looker Studio"]
# Imágenes en public/proyectos/tablero-low-cost/
imagenes:
  - src: "arquitectura.jpg"
    alt: "Diagrama de la arquitectura de la automatización: el equipo del cliente carga datos en planillas de Google Sheets con Apps Script, un repositorio en Python ejecutado por GitHub Actions sincroniza los datos con Supabase y genera el estado de resultados y backups mensuales en Drive, y Looker Studio consulta la base"
    caption: "Arquitectura de la automatización"
  - src: "pagina-principal.jpg"
    alt: "Página principal del tablero con accesos a Movimientos (General, Ingresos, Egresos y Detalles) y a Caja (Resumen en Pesos, Resumen en Dólares y Comparativo de Caja)"
    caption: "Página principal del tablero: movimientos y caja"
links:
  - { tipo: "demo", label: "Ver demo (datos de prueba)", url: "https://datastudio.google.com/reporting/dd8ef9d0-ae79-4b36-b0ff-8fa2fb6aacb8/page/p_85hb1x5m7d" }
---

## Solución implementada

- Carga de datos en planillas operativas de Google Sheets (movimientos, caja y tipo de cambio) y un maestro de datos con clientes, eventos, proveedores, áreas y bancos.
- Panel de alta, baja y modificación de los maestros y asignación de un identificador de sincronización por fila con Apps Script.
- Validación de las ediciones en las planillas para garantizar la integridad de los datos.
- Repositorio de sincronización en Python (detección de archivos, hash de filas e identificadores) que inserta, actualiza y da de baja lógica los registros en Supabase (PostgreSQL), con tablas y ENUMs nativos.
- Workflows programados con GitHub Actions que disparan la sincronización, generan el estado de resultados (EERR) del mes cerrado el día 1 y guardan backups mensuales en Google Drive.
- Dashboard en Looker Studio con resúmenes de movimientos y de caja en pesos y en dólares, y comparativo de caja.
- Migración histórica de una sola vez y entorno de staging en Supabase para pruebas end-to-end.
