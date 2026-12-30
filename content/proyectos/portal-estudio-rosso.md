---
titulo: "Portal de Gestión de Clientes"
contexto: "Estudio Rosso"
rol: "Desarrollador & Administrador de Datos"
periodo: "May. 2026 – Nov. 2026"
estado: "en producción"
orden: 4
resumen: "Portal web en producción para gestionar los clientes del estudio, con base de datos PostgreSQL en Supabase, automatizaciones con GitHub Actions, dashboards de seguimiento, monitoreo y backups semanales."
repo: ""   # Proyecto privado de un cliente: dejar vacío
tags: ["Supabase", "PostgreSQL", "Render", "Cloudflare", "GitHub Actions", "Looker Studio"]
# Solo capturas SIN datos reales de clientes (anonimizadas) o diagramas.
imagenes: []
links:
  - { tipo: "demo", label: "Ver landing", url: "https://www.estudio-rosso.com.ar/" }
---

## Desafíos técnicos

- Centralizar en un sistema web la información de clientes que se manejaba en planillas.
- Mantener el servicio disponible y los datos protegidos en producción.
- Reducir tareas manuales repetitivas del día a día del estudio.

## Solución implementada

- Portal web de gestión de clientes sobre PostgreSQL en Supabase, desplegado en Render con Cloudflare.
- Automatizaciones y tareas programadas con GitHub Actions.
- Flujos de datos con Excel y Google Sheets y dashboards en Looker Studio con KPIs de gestión.
- Monitoreo, auditorías de configuración y backups semanales de la base de datos.

## Impacto

El portal gestiona 80 clientes en producción, ahorra 8 horas semanales y facilita la comunicación del estado de cada cliente. Las automatizaciones con GitHub Actions ahorran 1 hora por día de trabajo manual, y los tableros con KPIs del negocio permiten tomar decisiones de inversión informadas.
