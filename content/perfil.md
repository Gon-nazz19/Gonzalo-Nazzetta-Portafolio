# Contenido del portafolio — fuente única de verdad

Todo el texto del sitio sale de este archivo. Si algo del diseño de Stitch
(`../portfolio(1)/portfolio/design/stitch/`, fuera del repo) no coincide con lo que está acá, manda este archivo.
Los campos marcados **[COMPLETAR]** los tiene que completar Gonzalo; mientras
tanto, el elemento correspondiente no se muestra (no inventar datos).

## Datos personales

- **Nombre:** Gonzalo Nicolás Nazzetta
- **Título del sitio:** Ingeniería y Análisis de Datos | Automatización de Procesos
- **Bajada:** Estudiante de 5.° año de Ingeniería en Sistemas de Información – UTN Facultad Regional San Francisco
- **Ubicación:** Freyre, Córdoba, Argentina
- **Email:** nazzettagonzalo@gmail.com
- **WhatsApp:** +54 9 3564 68-3232 (https://wa.me/5493564683232)
- **LinkedIn:** https://www.linkedin.com/in/gonzalo-nazzetta-b58430222
- **GitHub:** https://github.com/Gon-nazz19
- **CV descargable:** `/cv/CV_Gonzalo_Nazzetta.pdf`

## Sobre mí

Soy estudiante de 5.° año de Ingeniería en Sistemas de Información en la UTN Facultad Regional San Francisco y trabajo en datos y automatización de procesos. Mi proyecto final, junto a la Municipalidad de San Francisco, es un sistema que detecta y georreferencia daños viales con visión por computadora (YOLOv8).

Entre mayo y noviembre de 2026 trabajé en Estudio Rosso, donde desarrollé un portal web de gestión de clientes, automatizaciones con GitHub Actions y dashboards en Looker Studio. Antes desarrollé un pipeline de datos end-to-end para Metalúrgica Cesca con Python, n8n y Docker.

En DataStatLab trabajé en análisis de datos y modelos estadísticos aplicados a datos reales, además del diseño de encuestas de relevamiento y la presentación de sus resultados. Soy Investigador Inicial en GISAI y coautor de un paper sobre predicción de producción fotovoltaica presentado en RPIC 2025. También desarrollo con React y Node.js y diseño agentes de IA con la API de Anthropic.

**Indicadores (tarjetas tipo KPI):**
- 1 paper publicado — RPIC 2025
- Investigador Inicial — GISAI
- Análisis de datos — DataStatLab
- Miembro Scout desde 2016

## Experiencia

### Desarrollador de Automatización y Soluciones de Datos — Estudio Rosso
*May. 2026 – Nov. 2026* · etiqueta: `en producción`
- Construí dashboards web y tableros en Google Looker Studio con KPIs del negocio, que permiten tomar decisiones de inversión informadas.
- Diseñé flujos de datos con Excel y Google Sheets para la carga, organización, validación y seguimiento de la información operativa.
- Automaticé procesos y tareas programadas mediante GitHub Actions, ahorrando 1 hora por día de trabajo manual.
- Desarrollé e implementé en producción un portal web de gestión de clientes sobre PostgreSQL (Supabase), que gestiona 80 clientes, ahorra 8 horas semanales y facilita la comunicación del estado de cada cliente.
- Realicé el monitoreo y mantenimiento del portal (Supabase, Render, Cloudflare), con auditorías de configuración y backups semanales.

### Investigador Inicial (Categoría G) — GISAI, UTN San Francisco
*2024 – Actualidad*
- Grupo de Investigación en Inteligencia Artificial: investigación aplicada en inteligencia artificial y análisis de datos, con orientación en Ciencias de la Ingeniería y Tecnologías.
- Coautor y expositor del paper sobre predicción de producción fotovoltaica (RPIC 2025).

### Miembro Investigador — DataStatLab, UTN San Francisco
*2024 – 2026*
- Laboratorio interdisciplinario: desarrollo de modelos estadísticos y de machine learning aplicados a datos reales.
- Diseño e implementación de encuestas para relevamiento de datos, gestionando la recolección, estructuración y presentación de resultados.

### Docencia — UTN San Francisco
- Disertante en Cursos para la SECU (2025): diseño y dictado de cursos de sistemas e informática para estudiantes secundarios, desde el Laboratorio de Ingeniería en Sistemas.
- Tutor de Álgebra y Geometría Analítica (2024): acompañamiento a estudiantes en álgebra lineal, geometría vectorial y resolución de sistemas de ecuaciones.

## Proyectos

Resumen de cada proyecto para la tarjeta. El detalle (galería, links a docs, descripción larga) está en `content/proyectos/<slug>.md`.

### Detección Automática de Daños Viales con IA
*2026 – Actualidad · Proyecto Final de Ingeniería · UTN San Francisco · Municipalidad de San Francisco*
Sistema que procesa video de recorridos viales sincronizado con trazas GPS para detectar, clasificar y georreferenciar daños en las calles (baches y fisuras) con un modelo YOLOv8 entrenado con imágenes locales, y los muestra en una interfaz web con mapa interactivo, mapa de calor, KPIs y reportes PDF.
**Tags:** Python, YOLOv8, OpenCV, FastAPI, Celery, Redis, PostgreSQL, PostGIS, React, Leaflet.js, Docker, JWT
**Links:** ninguno por ahora

### Pipeline de Datos End-to-End — Metalúrgica Cesca
*2024 – 2025 · Vinculación UTN San Francisco*
Pipeline ETL que transforma archivos operativos desordenados en información estructurada para análisis gerencial: detección automática de archivos, limpieza y normalización con Python, control de duplicados y trazabilidad, carga y versionado en Google Sheets/Drive vía APIs, dashboards de KPIs en Looker Studio y segmentación de clientes con K-Means.
**Tags:** Python, n8n, Docker, Google Sheets API, Looker Studio, K-Means
**Links:** [COMPLETAR o no mostrar botón]

### Predicción de Producción Fotovoltaica — Paper RPIC 2025
*2024 – 2025 · GISAI*
Análisis de cinco años de datos reales de producción fotovoltaica (patrones intradiarios y estacionalidad) y comparación de modelos Holt-Winters y SARIMA en distintos horizontes de predicción.
**Tags:** Python, series de tiempo, SARIMA, Holt-Winters
**Links:** [COMPLETAR o no mostrar botón]

### Portal de Gestión de Clientes — Estudio Rosso
*2026 · en producción*
Portal web para la gestión y administración de clientes, con base de datos PostgreSQL en Supabase, despliegue en Render y Cloudflare, monitoreo y backups.
**Tags:** Supabase, PostgreSQL, Render, Cloudflare, GitHub Actions
**Links:** ninguno (proyecto privado de un cliente: no mostrar código ni capturas con datos reales)

### Tablero Low Cost de Movimientos y Caja — Estudio Rosso
*2026 · automatización para un cliente del estudio*
Tablero de movimientos y caja de bajo costo: carga en Google Sheets con Apps Script, sincronización en Python con GitHub Actions hacia Supabase (PostgreSQL), estado de resultados y backups mensuales en Drive, y dashboard en Looker Studio.
**Tags:** Google Sheets, Apps Script, Python, GitHub Actions, Supabase, PostgreSQL, Looker Studio
**Links:** [Ver demo](https://datastudio.google.com/reporting/dd8ef9d0-ae79-4b36-b0ff-8fa2fb6aacb8/page/p_85hb1x5m7d)

### Tablero de Datos de Huella de Carbono — Todo Láctea
*2026 · DataStatLab, UTN San Francisco*
Tablero de datos para medir la huella de carbono de la empresa Todo Láctea: diseño de encuestas, relevamiento y limpieza de datos, scripts para gráficos e informes de resultados.
**Tags:** Encuestas, limpieza de datos, visualización de datos, informes
**Links:** ninguno

### Números que Cuentan — Impacto Económico y Social de Eventos
*2025 – 2026 · DataStatLab, UTN San Francisco · Municipalidad de San Francisco*
Análisis de datos sobre el impacto económico y social de 8 eventos realizados en la ciudad de San Francisco, para la Municipalidad: diseño de encuestas, relevamiento y limpieza de datos, scripts para gráficos e informes de resultados.
**Tags:** Encuestas, limpieza de datos, visualización de datos, informes
**Links:** ninguno

### Automatización de Reportes en Excel
*2024*
Tablas dinámicas, gráficos y modelos de regresión logarítmica que se adaptan a entradas de datos variables, con actualización automática de rangos.
**Tags:** Excel, regresión
**Links:** ninguno

## Habilidades técnicas

Se muestran como chips agrupados por categoría, con un contador por categoría
(como en el ejemplo de referencia). Las marcadas con ★ también van en la grilla
de logos destacados.

- **Lenguajes:** Python ★, SQL ★, Java, JavaScript, TypeScript, HTML, CSS, Bash
- **Datos y análisis:** pandas ★, NumPy ★, análisis exploratorio de datos, estadística, series de tiempo (SARIMA, Holt-Winters, LSTM), K-Means, regresión logarítmica
- **BI y visualización:** Looker Studio ★, Power BI ★, Excel avanzado, Google Sheets ★, dashboards web
- **Bases de datos:** PostgreSQL ★, MySQL ★, Supabase ★, MongoDB, SQLite, Cloudflare D1, PostGIS
- **Automatización y DevOps:** n8n ★, GitHub Actions ★, Docker ★, Jenkins, Celery, Redis, Google Drive API
- **Frameworks:** React, Next.js, Node.js, Express.js, NestJS, Django REST Framework, FastAPI, Tailwind CSS, Material-UI, Leaflet.js
- **Cloud:** Google Cloud, Cloudflare Workers, Wrangler CLI, Render, Vercel
- **Control de versiones:** Git, GitHub, GitLab
- **Herramientas:** VS Code, IntelliJ IDEA, Jira, Postman, pgAdmin
- **IA y visión por computadora:** Machine Learning, Visión por Computadora, YOLOv8, PyTorch, OpenCV, DeepSort, RAG, Embeddings semánticos, MCP (Model Context Protocol), Cloudflare Workers AI, Gemini API, API de Anthropic (Claude), diseño de agentes de IA, prompt engineering

## Metodologías y conceptos

- UML (casos de uso, diagramas de clases, secuencia)
- Análisis de requisitos funcionales y no funcionales
- Análisis de procesos de negocio
- Metodologías ágiles (Scrum) y en cascada
- Diseño de APIs RESTful e idempotencia
- Diseño de transacciones ACID y manejo de concurrencia
- Testing manual y automatizado; diseño y ejecución de casos de prueba
- Trazabilidad de requerimientos y casos de prueba
- Calidad y trazabilidad de datos (ETL, control de duplicados, versionado)
- Documentación funcional y técnica

## Publicaciones

**Aplicación de Modelos Predictivos en la Estimación de Producción Fotovoltaica**
XXI Reunión de Trabajo en Procesamiento de la Información y Control (RPIC 2025) — UTN Facultad Regional San Francisco.
Coautor y expositor. También presentado en el seminario interno Smart Grids and IA (UTN Facultad Regional Córdoba).
**Link al paper:** [COMPLETAR o no mostrar botón]

## Formación

- **Ingeniería en Sistemas de Información** — UTN Facultad Regional San Francisco (2022 – Actualidad)
  - Orientación en análisis de datos, ciencia de datos e inteligencia artificial.
  - Graduación estimada: agosto 2027 (proyecto final en curso).
- **Bachiller en Economía** — Instituto Secundario, Freyre, Córdoba (2016 – 2021)
- **The Data Science Course: Complete Data Science Bootcamp** — Udemy, 365 Careers (2026 – en curso)
- **Idiomas:** Español nativo · Inglés intermedio (lectura de documentación técnica)
